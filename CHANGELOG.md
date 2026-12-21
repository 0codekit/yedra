# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
While yedra is below 1.0.0, breaking changes may land in minor releases.

## [Unreleased]

## [0.21.6] - 2026-12-21

### Added

- **WebSocket backpressure**: `ws.bufferedAmount` reports how many bytes passed
  to `send` are still queued, waiting for the client. `send` never blocks, so
  an endpoint streaming to a slow client had no way to notice it falling behind
  while the backlog grew in the server's memory.

### Changed

- **Dependencies updated**: `ws` to 8.23.4. Development moved to TypeScript 7.1,
  Biome 2.6.11 and vitest 5.1.2.

## [0.21.5] - 2026-11-20

### Added

- **WebSocket pinging**: `ws.ping(data?)` sends a ping frame, and `ws.on('pong')`
  and `ws.on('ping')` report the frames the client sends. Until now an endpoint
  had no way to tell a quiet connection from a dead one — a client that vanished
  without closing stayed "open" until TCP gave up, holding whatever the handler
  had allocated for it.

  ```typescript
  do(ws) {
    let alive = true;
    ws.on('pong', () => {
      alive = true;
    });
    const heartbeat = setInterval(() => {
      if (!alive) return ws.close(1001, 'Ping Timeout');
      alive = false;
      ws.ping();
    }, 30_000);
    ws.on('close', () => clearInterval(heartbeat));
  }
  ```

  Unlike `message`, `close` and `error`, these events are not queued before a
  handler is registered. A stale pong says nothing, and a client may ping
  without limit, so queueing them for an endpoint that never listens would let
  any client grow the server's memory.

- **`req.socketAddress` on every endpoint**, the IP address the request arrived
  from. Until now an application had no way to learn who was calling it — rate
  limiting, allowlists and audit logs all need the address, and nothing in the
  request itself can be trusted to state it.

  ```typescript
  async do(req) {
    await rateLimit(req.socketAddress ?? 'unknown');
    return { body: await handle(req.body) };
  }
  ```

  It is the other end of the TCP connection, which is the proxy when there is
  one in front. `X-Forwarded-For` is deliberately not consulted: it is set by
  whoever spoke last, so reading it without knowing your own proxy chain lets
  any caller claim any address. It stays available in `req.rawHeaders` for an
  application that does know. An IPv4 peer on a dual-stack listener is reported
  as `203.0.113.7` rather than in Node's `::ffff:203.0.113.7` form, so the value
  compares equal to the same address written anywhere else. WebSocket endpoints
  get it too, taken at the handshake.

- **`req.signal` on every endpoint**, which aborts when the caller goes away
  before its response was written. Until now a cancelled request ran to
  completion — the endpoint kept working and the result was written to a socket
  nobody was listening on — with no way to notice, so a slow upstream call or an
  expensive query could not be stopped.

  ```typescript
  async do(req) {
    const upstream = await fetch(url, { signal: req.signal });
    return { body: await upstream.json() };
  }
  ```

  It is an ordinary `AbortSignal`, so it goes straight into `fetch`, a database
  driver, or anything else that takes one, and `req.signal.aborted` can be
  checked between steps of work that does not. A request that was answered in
  full never aborts its signal, which is what makes it safe to hand to work that
  outlives the handler.

### Changed

- **Asset precompression is roughly seven times faster and no longer starves
  the app it runs beside.** Two independent problems, on a directory of 105 MiB
  of assets and two vCPUs: the pass took minutes, and while it ran the app was
  barely able to answer anything.

  The unresponsiveness was not CPU contention. `zlib`'s asynchronous functions
  each hold a libuv threadpool thread for the whole compression, and the pass
  raced brotli, zstd and gzip for each asset with `Promise.all`, four assets at
  a time — twelve jobs against a pool of four, which is the same pool `fs` and
  `dns.lookup` draw from. Every file read and every outbound connection the app
  made queued behind brotli for the duration: an `fs.readFile` measured 339 ms
  at the 95th percentile and 1.1 s at its worst, while the event loop sat idle
  at 1.5 ms of lag. Spare CPU does not help, because the wait is for a thread.
  The encodings are now awaited one after another and no more than half the pool
  is ever occupied, which puts the same reads at 3.2 ms.

  The duration was brotli quality 11. Measuring every level of all three
  encodings per file, brotli's cost is a cliff rather than a curve: levels 0 to
  9 all come in under 7 core-seconds per 105 MiB, level 10 switches to an
  expensive optimal parse and costs 39, and level 11 costs 102. It was 76% of
  the total for the last 1.8 MiB of a 19 MiB payload. Brotli now uses quality 8,
  the end of the cheap range, with zstd at 12 rather than 19 and gzip at 6
  rather than 9 on the same reasoning — 105 MiB of assets went from 90 s to 13 s
  on two vCPUs, for a payload that grew from 16.37% of the originals to 18.13%.

  No encoding was dropped, so no client's coverage changes. Assets are now
  compressed smallest first, so the document, stylesheet and entry bundle a page
  blocks on are covered in the first moments rather than behind a multi-megabyte
  source map earlier in the directory listing.

- **A caller that hangs up is recorded as `499`**, not `500`. Passing
  `req.signal` on means the endpoint rejects with an `AbortError` when the
  caller disconnects, and yedra would have logged that with a stack trace and
  counted it as a server error. It is now logged and counted as `499` — nginx's
  code for a client that closed the connection — and left unmarked on the span,
  since the server did nothing wrong. Nothing is written back either, for a
  response whose socket is already closed.

- **Dependencies updated**: `@opentelemetry/api` to 1.10.0, `mime` to 4.1.2 and
  `ws` to 8.23.0. Development moved to vitest 5 and Biome 2.6, and
  `pnpm run check` now covers the test fixtures as well as `src`.

### Fixed

- **A request whose connection is cut mid-upload no longer hangs forever.**
  `pipe` carries data but not failure, so a body that stopped arriving left the
  stream an endpoint was reading neither ended nor errored: the read never
  settled, and with it the request was never finished — no response, no log
  line, no metric, and everything the handler held kept alive behind it. The
  body now fails, so the endpoint unwinds as it does for any other broken body,
  and the request is recorded as `499`.

## [0.21.1] - 2026-08-11

CORS, and follow-up fixes to 0.21.0 — the latter all in the same classes of bug
that release set out to remove: stateful regular expressions, unhandled
rejections, and a limit that did not reach every body type.

### Added

- **`cors` on every endpoint**, and `serve.cors` for static assets. 0.21.0
  started answering `OPTIONS` but gave no way to put anything on the response
  except `Allow`, so a preflight could never be satisfied — which meant no
  cross-origin request beyond a "simple" one worked at all: no JSON body, no
  `Authorization`, no custom header.

  ```typescript
  new Post({
    cors: {
      origins: ['https://app.example.com'],
      headers: ['authorization', 'content-type'],
      credentials: true,
      maxAge: 600,
    },
    // …
  })
  ```

  Configured per endpoint rather than per app, so opening one route does not
  quietly open the rest. Each field is one `Access-Control-*` header and means
  what that header means: `origins` is `Allow-Origin`, `headers` is
  `Allow-Headers` (what a browser may send), `expose` is `Expose-Headers` (what
  JavaScript may read), `credentials` is `Allow-Credentials`, and `maxAge` is
  `Max-Age`. `origins` additionally takes a list or a predicate, the way
  `websocket.origins` does, since a header has no spelling for those.

  `headers` and `expose` take `'*'` as well as a list, because those headers
  do — yedra passes the wildcard through rather than making you enumerate, and
  rather than inventing an echo of `Access-Control-Request-Headers`. Worth
  knowing that the CORS safelist is narrower than it looks: `content-type` is
  safelisted only for form and plain-text values, so a cross-origin JSON
  request needs `headers: ['content-type']` or `headers: '*'`.

  A preflight carries `Access-Control-Request-Method`, naming exactly one
  method, so it is answered from *that* method's endpoint — which is what lets
  `GET` and `POST` on one path hold different policies. `Access-Control-Allow-
  Methods` names only the method asked about, since listing the others would
  claim they accept this origin when their own configuration may not.

  The headers go on the real response as well as the preflight, failures
  included: without `Access-Control-Allow-Origin` a browser hides the status
  from JavaScript, so a cross-origin caller sees an opaque network error rather
  than the 400 or 413 it was sent.

  **`credentials: true` rules out `'*'` anywhere** — `origins`, `headers` or
  `expose` — and the type enforces it. That is the specification's own rule
  rather than yedra's: `*` is a wildcard in an uncredentialed response and the
  literal character `*` in a credentialed one, where it therefore matches
  nothing. `Allow-Origin: *` is refused outright there, and reflecting whatever
  `Origin` arrived instead would defeat that check rather than honour it —
  "any site may act as the logged-in user and read the result" is almost never
  meant. `origins: () => true` says it explicitly where it really is, the same
  spelling `websocket.origins` uses.

  Note that an `Authorization` header the caller sets itself is *not* what
  `credentials` covers — that is the browser's ambient credentials, cookies and
  HTTP authentication. A bearer token is an ordinary header, belongs in
  `headers`, and works with `origins: '*'`.

  `Vary: Origin` is set whenever the answer depends on the request's origin,
  and appended to the `Vary: Accept-Encoding` a static asset already carries
  rather than replacing it. Only `'*'` is exempt, being the one configuration
  whose answer is a constant — a list of exactly one origin still varies,
  because the *presence* of the header differs even where its value cannot.

  `serve.cors` may be a function of the path, so one directory can serve fonts
  cross-origin while the application's own files stay same-origin.

### Changed

- **Dynamic responses default to `Cache-Control: no-store`.** A response with
  no `Cache-Control` and no `Expires` is *heuristically* cacheable: RFC 9111
  lets a shared cache invent a freshness lifetime for a cacheable status on a
  `GET`. yedra set the header only on static files, so a cookie-authenticated
  `GET /me` behind a CDN could be stored and handed to the next caller —
  only the `Authorization` header triggers the rule that keeps shared caches
  off an authenticated response, and cookie auth does not. An endpoint that
  returns its own `Cache-Control` still decides for itself, and static assets
  keep theirs.
- **`serve.headers` is documented as what it is**: the per-response security
  headers a served frontend needs — `Content-Security-Policy`,
  `Cross-Origin-Opener-Policy`, `X-Content-Type-Options`, `Referrer-Policy`,
  `Permissions-Policy`. It was introduced for CORS, which `serve.cors` now
  covers properly. The option is unchanged and still supported; it is merged
  before the CORS headers, so a leftover `Access-Control-*` value cannot
  override a negotiated one.

### Fixed

- **A `RegExp` with the `g` or `y` flag passed to `.pattern()` rejected every
  other value.** `RegExp.test` advances `lastIndex` on a global or sticky
  pattern and resumes from there, so `y.string().pattern(/[a-z]+/g)` accepted
  `'abc'`, rejected the next `'abc'`, and so on — the same mistake that
  `serve.immutable.pattern` was fixed for in 0.21.0. Both now go through one
  helper that drops `g` and `y` and keeps every other flag. `serve.immutable`
  rebuilt the pattern from `source` alone, so it was also silently discarding
  `i`.
- **A failing extra metrics collector took the process down.** The metrics
  server's request handler was an `async` listener that nothing caught, so a
  `metrics.get` that rejected became an unhandled rejection — fatal under
  Node's default — and left the response unfinished, hanging the scrape until
  the client gave up. The collector is now awaited before anything is written,
  a failure is answered with a 500, and the endpoint answers `HEAD` and sets
  `Content-Length`.
- **A WebSocket handler registered after an `await` missed `close` and
  `error`.** Messages were queued across that window but the other two events
  were dropped, so an endpoint that looked up a session before subscribing
  could wait forever for a socket that had already gone. All three events are
  queued until the first handler for them is registered.
- **An oversized `y.stream()` body was answered with a 500 rather than a 413.**
  A streamed body is handed to the endpoint before it is read, so the limit is
  only reached once the endpoint pulls from the stream — after `deserialize`
  returned, and past the point that mapped the failure onto a status. A
  `BodySizeExceededError` that comes back out of the endpoint is now a 413,
  which covers the endpoint that simply reads its stream. An endpoint that
  catches its own read errors still owns the outcome, as it should: unlike a
  buffered body, yedra does not do the reading and cannot answer for it. Only
  bodies that understate their length or send none at all reach this path at
  all; a truthful `Content-Length` is still refused up front.
- **WebSocket spans were named `incoming_ws_connection`, every one of them,**
  so traces could not be grouped by endpoint — the same defect the HTTP spans
  were fixed for in 0.21.0, in the one place that fix did not reach. They are
  now named `WS {route}` and carry `url.path`, `url.scheme` (`ws`/`wss`) and
  `http.route`, in place of the single retired `http.url` attribute. A handler
  that throws something other than an `HttpError` sets the span status to
  `ERROR`.

  `WS` rather than `{method} {route}`, though a handshake is literally a `GET`
  answered with a 101: the span lasts as long as the *connection*, so a
  request-shaped name would put a span of arbitrary length beside real
  requests, and a backend deriving request duration from server spans would
  fold hours of idle connection into its latency percentiles.
  `http.request.method` and `http.response.status_code` are omitted for the
  same reason — they are what invites that aggregation.
- **`y.raw` and `y.stream` documented an empty Media Type Object.** The content
  type itself was right; what was missing under it was any Schema Object, so a
  generator had nothing to go on and typed the body as `any` rather than as
  bytes. They now emit `type: 'string'` with `contentMediaType` — the OpenAPI
  3.1 spelling of what 3.0 wrote as `format: 'binary'`.
- **One unreadable file under `serve.dir` failed `build()` outright.** Assets
  are loaded with `Promise.all`, so a single rejection took the whole app down:
  `readdir` lists dangling symlinks, which `stat` refuses to follow, and any
  file can be deleted or have its permissions changed between the listing and
  the read. Such an entry is now skipped and reported, and the rest of the
  directory is served.
- **A 405 for a method yedra does not route at all carried no `Allow`
  header**, which RFC 9110 requires on every 405. A known method on the wrong
  route already sent one.
- **A client that disconnected mid-stream left the response waiting for a
  `drain` that never came**, holding the response and the source stream open
  for the life of the process. `close` and `error` end the wait too.

### Changed

- **An optional path segment is documented without its `?`.** `/x/:id?`
  produced the path template `/x/{id?}`, which names a parameter called `id?`
  that the operation never declares, and put a `?` into the `operationId` built
  from it; an optional literal produced `/x/def?`, which reads as the start of
  a query string. Both are now documented as the path with the segment
  present, which is as close as OpenAPI can get. Matching is unchanged.

## [0.21.0] - 2026-08-10

A large renovation release. Every constraint in the schema library is now built
on one mechanism, schemas can be shared with the browser, request bodies are
bounded, and static assets are compressed.

Most applications only need to check the **Breaking Changes** section below.
`.default(null)`, the stricter numeric coercion, and strict objects now reporting
keys named after `Object.prototype` members are the changes that can alter
behaviour without a compile error. Anything generating clients from
`openapi.json` should note that the document is now OpenAPI 3.1.

### Breaking Changes

- **`connectMiddlewares` has been removed**, along with the `ConnectMiddleware`
  type and the `connectMiddlewares` option on `build()` and `listen()`. The
  Express/Connect middleware chain was lightly used and untested.
- **The `Log` class has been removed.** It wrapped `console.debug`/`info`/
  `warn`/`error` with no levels, filtering, formatting or context, and had to
  be instantiated first, so `new Log().info(x)` was strictly more typing than
  `console.info(x)`. Use `console` directly, or a real logging library.
- **`.default()` now only substitutes for `undefined`, not `null`.**
  Previously `y.number().default(0).parse(null)` returned `0`; it now throws.
  Use the new `.nullable()` to allow `null` explicitly. This is a silent
  behaviour change — no compile error — so it is worth grepping for
  `.default(`.
- **Numeric coercion is stricter.** `y.number()` and `y.integer()` accept only
  a finite decimal number, where they used to accept whatever `parseFloat` or
  `Number` would read. Partially numeric strings are rejected instead of
  silently truncated (`'25px'` used to parse as `25`), as are blank strings
  (`''`, `'  '`, previously `0`), non-decimal literals (`'0x10'`, previously
  `16`), and the infinities — `'Infinity'` and `'1e400'`, along with a
  `Number.POSITIVE_INFINITY` or `NaN` passed directly, none of which survive
  `JSON.stringify` as anything but `null`. Decimal strings such as `'42'`,
  `'-2.5'`, `'1e3'` and `' 42 '` are still accepted, in bodies as well as in
  query parameters.
- **`y.either` selects its option from the request's `Content-Type`** instead
  of trying each in turn. See *Fixed* — the previous behaviour could not work.
  The first matching option wins, so catch-all options (`y.raw()` and
  `y.stream()` without an explicit content type) must be listed last. To accept
  several shapes of the *same* content type, use `y.union`.
- **Content types are matched on the media type alone**, ignoring parameters and
  case, so `application/json; charset=utf-8` and `Application/JSON` now select
  the same option as `application/json`. Previously the whole header had to match
  a body type's content type verbatim — see *Fixed*.
- **`y.object` and `y.record` reject arrays.** `y.object({}).parse([])`
  previously succeeded, and `y.record(...)` turned an array into
  `{ "0": ..., "1": ... }`.
- **`y.object` reports keys named after `Object.prototype` members.** A key
  called `toString`, `constructor`, `valueOf` or `__proto__` used to count as
  part of the shape and be dropped in silence; a strict object now reports it as
  `Unrecognized`, like any other unknown key. See *Fixed*.
- **Registering two endpoints on the same path and method now throws.**
  Previously the duplicate was accepted silently — and the server ran the
  first while the generated documentation described the *last*, so the docs
  described an endpoint that never executed. Paths are compared by what they
  match, so `/u/:id` and `/u/:slug` count as the same route.
- **Values may nest at most 256 levels deep.** See *Fixed*; real payloads are
  nowhere near this, but recursive schemas previously had no bound at all.
- **Request bodies are limited to 10 MiB by default**, and oversized requests
  are answered with `413`. Configure with `maxBodySize` per app or per
  endpoint, or `Number.POSITIVE_INFINITY` to disable. See *Added*.
- **WebSocket connections from other origins are refused by default.**
  WebSockets are not covered by the same-origin policy, so previously a page on
  any site could open a connection to your server and the browser would attach
  the user's cookies to it. yedra now accepts a browser connection only when
  its `Origin` matches the host being requested. Clients that send no `Origin`
  — anything that is not a browser, and so carries no ambient credentials — are
  unaffected, as are same-origin browser apps.

  If your frontend and API are on different domains, list the origins that may
  connect: `websocket: { origins: ['https://app.example.com'] }`, or pass a
  predicate. `websocket: { origins: () => true }` restores the old behaviour.
- **WebSocket messages are capped at `maxBodySize`** (10 MiB by default)
  rather than the `ws` default of 100 MiB, so a WebSocket can no longer carry
  ten times what any HTTP endpoint on the same app accepts. Configure it
  separately with `websocket.maxPayload`.
- **`tls` now takes Node's `https.ServerOptions`** instead of just
  `{ key, cert }`. Existing `{ key, cert }` config keeps working, since those
  are the same option names.
- **Static assets are compressed by default**, with brotli, zstd and gzip.
  Responses gain `Content-Encoding`, `Vary: Accept-Encoding`, and an
  encoding-specific `ETag` suffix. Set `serve.compress: false` to restore the old
  behaviour. Compression happens in the background rather than before the port is
  bound, so assets requested in the first moments after startup are served
  uncompressed; await `context.assetsCompressed` for a settled state.
- **The export surface has been split by role.** `y.*` now holds only what
  describes data — schemas, plus the `raw`/`stream`/`json`/`either` body types.
  Everything that builds a server is a top-level export of `yedra`. In
  practice: `y.parseEnv`, `y.validatePath`, `y.SecurityScheme` and
  `y.BadRequestError` (and the other error classes) are now `parseEnv`,
  `validatePath`, `SecurityScheme` and `BadRequestError`, imported directly
  from `yedra`. The error classes and `SecurityScheme` were
  previously exported *both* ways; that duplication is gone. As a result,
  `yedra`'s `y` differs from `yedra/schema`'s by exactly the four body types,
  which read a request stream and cannot work in a browser.
- **`y.array(schema)` and `.doc({ description, example })` have been removed.**
  Both were already marked `@deprecated`; use `.array()` and
  `.describe(description, example)`.
- **Response header names are lowercased, and may be arrays.** The type is now
  `Record<string, string | string[] | undefined>`, so an array can set a header
  once per element — the only way to send more than one `Set-Cookie`. Names are
  lowercased before being sent, which fixes returning `Content-Type` or
  `Content-Length` in any other case; see *Fixed*.
- **`Content-Length` on a buffered response is computed, not merged.** A value
  returned by an endpoint used to win, and a wrong one leaves the client waiting
  for content that never comes. A streamed response still keeps whatever the
  endpoint set, since there the endpoint may well know the size.
- **`parseEnv` throws instead of calling `process.exit(1)`.** A library has no
  business terminating the process: the caller could not catch it, log it in
  their own format, fall back to a default, or test the failure. The failing
  variables are in the message, and the `ValidationError` is the error's `cause`.
- **`YedraWebSocket` uses `ws.on(event, handler)`** in place of the `onmessage`
  and `onclose` setters, which looked like DOM properties but appended handlers
  rather than replacing them. `socket.onmessage = cb` becomes
  `socket.on('message', cb)`. There is now an `error` event too, so a handler can
  see a connection failure at all — see *Fixed*.
- **`Issue.path` is now `(string | number)[]`** rather than `string[]`, so that
  array indices are numbers and object keys stay strings. `withPrefix` accepts
  either.
- **A formatted validation error truncates each issue.** The 20-issue cap alone
  did not bound the message, since an issue quotes the value it rejected; a
  single bad `y.enum` field could return as much as the body limit allowed. Paths
  are capped at 100 characters and messages at 150. `ValidationError.issues`
  still holds everything, untruncated.
- **Subclassing `Schema` has changed.** Implement `parseValue` and
  `baseDocumentation` instead of overriding `parse` and `documentation`; the
  base class now runs refinements and merges documentation around them. This
  only affects code that subclasses `Schema` directly.
- **The generated document is OpenAPI 3.1** (`3.1.1`) rather than 3.0.2, whose
  Schema Objects are JSON Schema 2020-12. Concretely:
  - `.nullable()` emits `type: [T, 'null']` instead of 3.0's bespoke
    `nullable: true`, and wraps in `anyOf` where there is no plain `type` to
    extend, such as beside a `$ref`.
  - `y.null()` emits `type: 'null'`, which is now valid — in 3.0 it never was.
  - `.describe(description, example)` emits `examples: [example]` rather than
    `example`, which JSON Schema deprecates in favour of the array form.
  - `y.uuid()` emits `format: 'uuid'`, and an enum whose options are all numbers
    is documented as `type: 'number'` instead of `type: 'string'`.
- **`y.discriminatedUnion` documents as a plain `oneOf`**, with no
  `discriminator`. OpenAPI resolves a discriminator through the schema *names* in
  its mapping, so it is only meaningful when the members of the `oneOf` are
  `$ref`s; beside inline members — which is what object schemas produce — it is a
  document that generators reject or quietly ignore. The `oneOf` describes the
  same set of values; only the hint about which field selects the branch is lost.
- **Endpoints that take a body document a `413`**, alongside the `400` they
  already did, since `maxBodySize` applies to every one of them.
- **Node 22.15 or newer is required**, now declared in `engines` and tested in
  CI against 22.15, the latest 22 and the latest 24. 0.20.x already required
  Node 22 in practice, through an accidental iterator-helper usage, but said
  nothing about it. 22.15 is where `zlib.zstdCompress` landed, and static asset
  compression treats zstd as required rather than best-effort — see *Added*.

### Added

- **`y.discriminatedUnion(key, ...options)`**, a union of object schemas
  chosen by the value of a shared field. Because the branch is picked before
  parsing, a failure reports only what is wrong with the branch the caller
  meant. For a three-option shape, a single mistyped field produced nine
  issues under `y.union` — including complaints from branches the caller never
  intended — and produces two here. It documents as a `oneOf`.
- **`.nullable()`** on every schema, allowing `null` in addition to the
  schema's own type, and documented as `type: [T, 'null']`. This replaces the
  `y.union(schema, y.null())` workaround. It composes with `.optional()` and
  `.default()`.
- **Request body limits.** `maxBodySize` on `build()`/`listen()` sets an
  app-wide cap (10 MiB by default); the same option on any endpoint overrides
  it. Enforced twice — a request declaring an oversized `Content-Length` is
  refused before its body is read, and the body stream is capped, so chunked
  uploads and clients that understate their length are cut off as they arrive
  rather than after being buffered. Applies to every body type, including
  `y.raw` and `y.stream`.
- **`PayloadTooLargeError`** (HTTP 413, code `content_too_large`).
- **`HEAD` and `OPTIONS` are supported.** Both previously returned `405`. A
  `HEAD` request is answered exactly like the equivalent `GET` — same status,
  same headers, including `Content-Length` where it is knowable — with no body,
  and works for endpoints and static files alike. `OPTIONS` returns `204` with
  an `Allow` header listing the methods that path accepts, and a `405` now
  carries the same `Allow` header. yedra does not add CORS headers of its own;
  set those on the response or through `serve.headers`.
- **`Content-Length` is set on buffered responses**, rather than leaving
  everything to chunked encoding.
- **Static asset compression.** Assets are compressed with brotli, zstd and
  gzip once, so there is no per-request CPU cost, and the best encoding the
  client accepts is served — brotli first, since a variant built once and served
  many times is worth the better ratio. Files below
  `serve.compress.threshold` (1024 bytes) and already-compressed content types
  are skipped, and a variant is kept only if it is actually smaller.
  `Accept-Encoding` is parsed per RFC 9110: a higher `q` wins, `q=0` is a
  refusal, `*` stands for every token not named outright, and a malformed `q` is
  treated as a refusal rather than as acceptance. No browser sends `q` at all, so
  in practice the choice falls to yedra's own order. Each encoding gets its own
  `ETag` alongside `Vary: Accept-Encoding`, so a shared cache cannot serve a
  client an encoding it did not request. Disable with `serve.compress: false`.
  Dynamic responses are not compressed.

  The work runs in the background, four files at a time, after the server is
  listening: brotli and zstd at high quality are entirely CPU-bound, and doing a
  large asset directory up front held the port closed for seconds.
- **`context.assetsCompressed`** resolves once every asset has been compressed.
  Await it where the uncompressed window matters, such as a test asserting on
  `Content-Encoding`. `stop()` awaits it too, so a stopped server leaves no work
  running. It never rejects: a failure to compress is logged and leaves the asset
  served as-is.
- **`/index.html` is served at `/`**, as web servers conventionally do.
- **Full TLS configuration.** Because `tls` is now `https.ServerOptions`,
  mutual TLS (`ca` plus `requestCert`), `minVersion`, cipher selection and
  `SNICallback` all work. Previously only a static key and certificate could
  be supplied, which covered only the case a reverse proxy handles better.
- **`context.port` and `context.metricsPort`** report the ports actually bound.
  Passing `0` asks the operating system for a free port, which is the reliable
  way to run a server in a test without coordinating port numbers.
- **`.length(n)` on `y.string()`**, and **`.min(date)` / `.max(date)` on
  `y.date()`**.
- **`HttpError` and its subclasses accept an `ErrorOptions` argument**, so the
  originating error can be preserved as `cause`.
- **`Issue`, `PathSegment` and `Refinement` are exported**, making it possible
  to inspect `ValidationError.issues` with full typing.
- **A `Connection: close` response header** when a request is answered before its
  body has fully arrived, so a client knows the connection is finished with rather
  than discovering it by reusing a dead socket.
- **Project tooling**: a `build` script (the package declared
  `main: dist/index.js` but had no way to produce it), `typecheck` and `format`
  scripts, a `prepublishOnly` gate, and a GitHub Actions workflow running lint,
  typecheck, tests and build against Node 22 and 24.

### Fixed

- **A connection was destroyed after every static file, 404 and `OPTIONS`
  response.** The teardown for a refused body keyed on `readableEnded`, which
  only becomes true once something has *read* the request stream — and nothing
  reads it on those paths. So a healthy connection was torn down after each such
  response, and the next request to reuse that socket, which is what every
  browser and every reverse-proxy upstream pool does, got a hang-up. It is keyed
  on `complete` now, which is what distinguishes a body that never finished
  arriving from a request that never had one.
- **An oversized WebSocket message killed the process.** `ws` emits `error` for a
  frame beyond `maxPayload`, an `EventEmitter` throws when it emits `error` with
  no listener, and yedra registered none — so the limit meant to bound a message
  was a way to shut the server down from outside. Handlers are attached on the
  server and on each connection, and the new `error` event passes the failure to
  the endpoint as well.
- **A response header in any case but lower broke the response.** Header names are
  case-insensitive, object keys are not, and `writeHead` appends rather than
  replaces: an endpoint returning `Content-Type` got the nonsense
  `application/problem+json, application/json`, and one returning `Content-Length`
  got two of them, which is a framing error a client rejects outright and an
  intermediary may resolve differently. Names are lowercased before anything is
  filled in.
- **`application/json; charset=utf-8` was answered with a 400.** Body types
  compared the whole `Content-Type` header against their own, so the parameter
  that a great many clients send made the media type unrecognisable. Inside
  `y.either` it was quieter and worse: the JSON option stopped matching and a
  trailing catch-all won, handing back a `Buffer` where the types promised a
  parsed object.
- **A key named after an `Object.prototype` member vanished from a strict
  object.** The unrecognised-key check used `in`, which walks the shape's
  prototype chain, so `toString`, `constructor`, `valueOf` and `__proto__`
  counted as part of the shape and were dropped without a word. This is the same
  mistake `Object.hasOwn` fixed for the required-key check, in the other
  direction.
- **A single validation issue could carry the whole request body.** The 20-issue
  cap bounded how many issues were formatted, but not their size: a message
  quotes the value it rejected, so one bad `y.enum` field returned as much as the
  body limit allowed, and a path built from `y.record` keys did the same. Both are
  capped, separately, so that a deep path cannot push the message out.
- **`y.stream()` did not stream.** Its `ReadableStream` enqueued from a loop
  inside `start`, which never consults `desiredSize`, so a consumer slower than
  the client uploads made the queue grow without bound — the whole point of
  streaming a body rather than buffering it. It bridges through
  `Readable.toWeb` now, with backpressure intact.
- **A 204 carried `Content-Length: 0`**, which RFC 9110 forbids outright, as did a
  304, which replaces a response rather than describing a zero-length body.
- **`OPTIONS` on a path served by a function `fallback` returned 404**, and the
  `Allow` header on a 405 omitted `GET` for it. Only the string form of
  `fallback` registered a file, and the method list checked only for that.
- **`stop()` resolved before the server had actually closed.** It waited on the
  in-flight request count and then returned, without awaiting `close`, so a caller
  could not know when the port was free. It now awaits both servers closing —
  dropping idle keep-alive sockets at once rather than waiting out their timeout —
  along with the requests in flight and any background compression.
- **A global `immutable.pattern` matched every other file.** `RegExp.test`
  advances `lastIndex` on a pattern with the `g` flag, and assets are loaded
  concurrently, so which files got the immutable `Cache-Control` was down to
  chance. The pattern is copied without its flags.
- **`y.either` never fell through to its second option.** Two independent bugs:
  the `try`/`catch` wrapped an un-awaited promise, so a rejected option was
  never caught and the loop never advanced past the first; and the body was
  read in full *before* the content type was checked, so even with `await` the
  second option would have received an exhausted stream. It only appeared to
  work when the first option accepted everything. Selection is now made from
  the content type up front, which is the only sound approach for a stream that
  can be read once.
- **Constraints could not be chained.** `y.string().min(3)` returned a wrapper
  that had lost `.email()` and `.pattern()`, and no ordering worked when two of
  them were needed. Worse, the wrapper's `min`/`max` guessed whether they were
  operating on a string or an array by inspecting `documentation().type`, which
  produced wrong output behind `y.lazy` — an array received `minLength` and a
  "characters" error message. Every constraint is now a refinement returning
  the concrete schema type, so they compose in any order.
- **Routes with an uppercase path segment matched nothing at all.** `/Users`
  matched neither `/Users` nor `/users`, because the path validator permitted
  uppercase but matching only lower-cased the incoming path.
- **Object schemas mistook inherited members for supplied values.**
  `y.object({ toString: y.string() })` reported a type error rather than
  `Required`, because presence was tested with `in`. Now uses `Object.hasOwn`.
- **`y.record` could have its prototype reassigned** by an input key of
  `__proto__`. Results are now built with `Object.fromEntries`.
- **The metrics server was never closed** by `context.stop()`, keeping the
  process alive after shutdown.
- **`Counter.wait()` supported only one waiter** and kept a stale resolver, so
  a later increment could resolve an already-settled promise.
- **Standard Schema**: the `~standard` property allocated a new object on every
  access and is now cached per schema, and issue paths no longer coerce
  numeric-looking object keys (`{ "0": ... }`) into array indices.
- **yedra silently required Node 22.** OpenAPI generation used
  `Set.values().map()`, an ES2025 iterator helper, while `engines` said nothing
  at all. Rewritten, and the requirement is now declared and tested.
- **Unhandled rejections in the request handler.** The handler is now `async`
  with a top-level `catch`, and failures are answered with a 500 where the
  socket still permits it.
- **`y.date()` used a brittle `toString() !== 'Invalid Date'` check**, and
  accepted an invalid `Date` instance. Now checks `Number.isNaN(getTime())`.
- **Static file paths broke on Windows**, where `readdir` returns platform
  separators but URLs always use `/`.
- **The WebSocket close reason was typed as `string`** but `ws` emits a
  `Buffer`; it is now decoded before being handed to handlers.
- **An async WebSocket handler that rejected took the process down** as an
  unhandled rejection, since nothing awaited it. Rejections are reported instead.
- **`listen()` resolved before the server was accepting connections.** It
  started the server but never waited for the `listening` event, so a caller
  could race the socket, and a failure to bind — `EADDRINUSE`, say — surfaced
  as an uncaught error event rather than a rejected promise.
- **Path parameters were not percent-decoded.** `/u/a%20b` produced
  `req.params.id === 'a%20b'` rather than `'a b'`. Decoding is done per
  segment, so an encoded `/` stays inside the value it belongs to, and a
  malformed escape no longer matches instead of throwing.
- **Static files whose names contain spaces or non-ASCII characters were
  unreachable**, because lookups used the still-encoded request path against a
  map keyed by real file names.
- **The Prometheus output was not valid exposition format.** It had no `HELP`
  or `TYPE` lines, and exposed `yedra_request_duration_sum` with no matching
  `_count`, which is not a usable summary. The duration metric is now
  `yedra_request_duration_seconds` with both `_sum` and `_count`, carrying the
  unit suffix Prometheus expects. **The old metric names are gone**, so
  dashboards and alerts referencing them need updating.
- **OpenTelemetry spans were close to useless.** Every span was named
  `incoming_request`, so traces could not be grouped by endpoint; the
  attributes used the retired `http.method`/`http.url`/`http.status_code`
  names; and the status was never set, so a 500 did not appear as an error.
  Spans are now named `{method} {route}` — `GET /users/{id}` — and carry
  `http.request.method`, `url.path`, `url.scheme`, `http.route` and
  `http.response.status_code`, with `ERROR` set for 5xx only, since a 4xx is
  the caller's fault. **These attribute names changed**, so any dashboard
  querying the old ones needs updating.
- **`y.union` reported every option's failure at once.** For a union of object
  shapes this buried the real mistake under the other branches' missing
  fields. It now reports the option that came closest — the one with the
  fewest issues. Where the options share a field identifying which is meant,
  `y.discriminatedUnion` is exact rather than heuristic.
- **Two `y.lazy` schemas sharing a name silently collapsed.** Both rendered as
  the same `$ref`, so one endpoint was documented with the other's shape. This
  is now an error at documentation time.
- **`operationId` contained the braces of path parameters** — `x_{id}_get` —
  which breaks generators that use it as a function name. Braces are stripped,
  and because that can make two distinct paths collide, duplicate
  `operationId`s are now rejected rather than silently emitted.
- **Deeply nested input crashed a recursive schema.** A schema built with
  `y.lazy` recurses once per level of the input, so roughly a thousand levels
  of untrusted JSON overflowed the call stack. The resulting `RangeError` is
  not a `ValidationError`, so it escaped as a 500. Parsing now stops at 256
  levels and reports it as an ordinary validation failure, which an endpoint
  turns into a 400.
- **Validation errors could be enormous.** The message is built from every
  issue, and an invalid array produces one issue per element, so a 100 KB
  request could produce a 3 MB error response — thirtyfold amplification, and
  proportionally worse at the body size limit. At most 20 issues are now
  formatted, followed by a count of the rest. `ValidationError.issues` still
  holds every one.
- **A field literally named `__proto__` was silently dropped.** Assigning it
  on the result object reassigns the prototype instead of creating a key, so
  the parsed value vanished. This matched a bug already fixed in `y.record`.
- **An endpoint returning an `undefined` header value crashed the response.**
  The response type is `Record<string, string | undefined>`, so
  `{ 'x-thing': condition ? value : undefined }` is meant to mean "do not set
  this header" — but the value reached `writeHead`, which rejects `undefined`
  as malformed and threw, turning the response into a 500. Undefined values are
  now dropped.

### Changed

- **The schema library is browser-safe.** `yedra/schema` exposes the full
  validation API with no Node-only imports or globals, so a schema can be
  defined once and used in both the backend and the frontend. A test walks
  every module reachable from the entry point — following dynamic `import()`
  as well as static imports, since bundlers pull both in — and fails on any
  Node import or global.
- **`describe` is a refinement** whose check always passes, rather than a
  separate documentation field. All documentation now merges by a single rule:
  later refinements override earlier ones for the same keyword, `describe`
  included. Previously a description won regardless of where it appeared in the
  chain.
- **`DocSchema` has been removed.** `.describe()` returns the same schema type
  instead of a wrapper, so it can be freely interleaved with constraints.
- **The `uuid` dependency has been dropped** in favour of a regex, removing a
  runtime dependency from the browser bundle. Validation is unchanged: version
  4, variant 1.
- **Dependencies updated**, including Vitest 4 and Biome 2.5.7. The toolchain is
  pnpm throughout; the last Bun references are gone.
- **Linting is stricter.** Biome runs its recommended rules plus four chosen
  additions — `noShadow` and `noForIn`, which each caught real bugs during this
  release, and `useReadonlyClassProperties` and
  `useConsistentMemberAccessibility`, which hold the codebase to conventions it
  already follows. The project reports nothing, with a single inline
  suppression that carries a reason.
- **`noUncheckedIndexedAccess` is enabled**, and test files are typechecked —
  both of which caught real bugs that had been invisible.
- **The compilation target is ES2023**, which Node 22 supports in full.
- **The README has been rewritten.** It previously documented `y.intersection`,
  `y.undefined`, `y.parse`, `app.docs()` and `bun create`, none of which exist.

### Removed

- `connectMiddlewares` and the `ConnectMiddleware` type.
- `y.array(schema)` and `.doc()`, both previously deprecated.
- The `DocSchema` class.
- The `Log` class.
- The `onmessage` and `onclose` setters on `YedraWebSocket`, replaced by `on`.
- The `uuid` runtime dependency.

[Unreleased]: https://github.com/0codekit/yedra/compare/v0.21.6...HEAD
[0.21.6]: https://github.com/0codekit/yedra/releases/tag/v0.21.6
[0.21.5]: https://github.com/0codekit/yedra/releases/tag/v0.21.5
[0.21.1]: https://github.com/0codekit/yedra/releases/tag/v0.21.1
[0.21.0]: https://github.com/0codekit/yedra/releases/tag/v0.21.0
