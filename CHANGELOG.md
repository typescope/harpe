# Changelog

## Unreleased

## 0.16.0 — 2026-12-21

Requires Jo 0.15.0. Jo 0.15 uses SAST format 3.0, so packages built with Jo
0.14 do not load there, and Harpe 0.15.x stays the release for Jo 0.14.
`harpe-caps` has no API changes and moves to 0.16.0 with `harpe`.

**Projects move to Jo 0.15.** Set `jo = "0.15"` in every `jo.toml`, including
sandbox manifests, and depend on `harpe` and `harpe-caps` `"0.16"`. Tests use
`jtest-python` `"0.3"`. Run `jo lock` afterwards.

**Union methods live in companion sections.** Jo 0.15 removes method bodies in
`union` definitions. `Tool.ParamType.schema` and `Anthropic.Cache.toDict` keep
their names and behavior, now defined in each union's companion section.
Projects that define methods in their own unions must move them the same way,
as in `section Cache` with `def (cache: Cache) toDict`.

## 0.15.1 — 2026-12-10

Requires Jo 0.14.0 or later. `harpe-caps` has no API changes and moves to
0.15.1 with `harpe`. This release removes the `RunCodeTool` `maxConcurrent`
constructor argument as described below.

**`RunCodeTool` no longer bounds concurrent runs.** Its per-instance semaphore
and the `maxConcurrent` constructor argument are removed: concurrent runs were
already isolated, and a fixed per-process cap neither matched the host's
capacity nor protected a multi-user deployment. Bound concurrency where the
deployment decides it — `ToolCallExecutor.parallel(maxConcurrent)` per turn,
`sandbox/run.sh`, or the host. Drivers that passed `maxConcurrent` must drop it.

## 0.15.0 — 2026-11-16

Requires Jo 0.14.0 or later. `harpe-caps` has no API changes and moves to
0.15.0 with `harpe`. This release changes the `RunCodeTool` constructor,
multipart upload ownership, and HTTP route fallback behavior as described below.

**`RunCodeTool` selects the sandbox's exact build record.** Its required
`module` constructor argument and the Jo compatibility line in
`sandbox/jo.toml` identify the target, so other built modules or compiler
versions no longer affect compilation. This breaks the constructor API: pass the
module immediately after the sandbox path, for example
`RunCodeTool(sandboxDir, "guest", approvalDeadline = 610)`.

**Keep stdout from a crashed guest program.** `RunCodeTool` returns the output
produced before a crash ahead of the crash diagnostic, and records both in the
existing `harpe.tools.runCode.ran` entry's `output` field.

**Typed host filesystem bindings support replacement, touching, and cleanup.**
`harpe.ffi.os` now exposes `replace(src, dst)`, `utime(path)`, and `rmdir(path)`.
`harpe.ffi.shutil` exposes `rmtree(path, ignore_errors = ...)`, preserving
Python's filesystem behavior and exceptions.

**Open workbooks stored without a filename extension.** `OpenpyxlExcel` reads
the file's content through a binary stream, so a valid workbook stored under a
content hash opens normally. The stream stays open for lazy row reads and is
released by `Workbook.close()` or immediately if loading fails.

**`WebApp` rejects wildcard bind addresses as its HTTP host.** Passing
`0.0.0.0`, `::`, or another spelling of the unspecified IPv6 address as `host`
now fails at construction with a configuration error. Set the server's bind
address separately and give `WebApp.host` the hostname clients request.

**Multipart uploads are staged and cleaned up with the response.**
`request.form(uploadDir)` now writes into a private per-request temporary
subdirectory of the selected directory. Harpe removes remaining staged files
after response exhaustion or close, including error and disconnect paths.
This changes file ownership: move or copy accepted files selected with
`form.files(name)` outside staging to retain them. The caller's directory and
retained files are not removed. Forms without stored file parts create no
staging directory, and `request.form()` still refuses file storage.

**An empty budget-forced final reply fails the turn clearly.** After
`maxToolRounds` is spent, a reply with no tool calls and no non-whitespace text
now returns `TurnResult.Failed("tool budget reached and the final reply was empty")`
instead of an empty success. Existing failed-turn context rollback applies;
the journal retains the recorded traffic and failure diagnostic.

**Replay sandbox audit entries after execution and approval timeouts.** Records
written before the program was stopped now reach the turn's contextual logger
before the timeout event, just as they do when a program finishes normally.

**Decode guest stdout and stderr as UTF-8 with replacement**. This way, output that is
not valid UTF-8 (for example a multi-byte character cut by `head -c`) no
longer fails `RunCodeTool` as an internal error.

Direct callers of `harpe.ffi.subprocess.Popen` must now supply the `encoding`
and `errors` keyword arguments. Use `encoding = "utf-8"` and
`errors = "replace"` to match `RunCodeTool`.

**Incomplete Responses replies report the provider's reason.** The OpenAI and
OpenRouter Responses adapters distinguish output-token limits from content
filters and other reasons. They keep any text with a reason-specific marker,
omit partial tool calls, and avoid leading blank lines when no text was returned.

**Routes can capture named path segments.** A route such as
`Get("/users/:id", ...)` matches one segment in place of `:id`; the handler
reads the captured value with `request.pathParam("id")`.

**A path claimed by one verb no longer answers 405 when another verb is used.**
Previously, `POST /api/info` against a table that only has `GET /api/info`
returned 405 with an `Allow` header. It now falls through to the fallback,
like any other unmatched request. A prefix route whose method matches is
preferred over an exact route whose method does not. Applications that needed
the 405 signal should handle the unmatched method in the fallback.

## 0.14.0 — 2026-10-13

Requires Jo 0.14.0 or later. Harpe and `harpe-caps` move to the Jo 0.14
compatibility line.

- Replace the bundled testing library with the published `jtest` and
  `jtest-python` packages. Framework, CLI, and PDF template tests now import
  `jtest`; configure parallel workers with `JTEST_WORKERS`.
- Stop publishing `harpe-testing-python` and its API documentation from Harpe.
- Update test projects to `jtest-python` 0.2, which supports Jo 0.14. Its
  `Runner.runWithArgs` now exits with a non-zero status when tests fail and
  returns no result; use `Runner.run` when custom failure handling is needed.

## 0.13.0 — 2026-09-28

**Model attempts are logged uniformly by the turn engine.** Every attempt now
starts with `harpe.model.send`, followed by `harpe.model.replied` or
`harpe.model.failed`, so their timestamps measure provider latency and every
adapter produces the same sequence. Usage is recorded beside a successful reply.
The `status` field is removed from `harpe.model.failed`; when available, an HTTP
status is preserved in its `error` text instead.

This changes the custom-model API. A `Model` implementation must provide its
`name` and `provider`, and a directly implemented `Model.Session` must expose the
`model` that created it. `Session.reply` and its callback no longer `receive`
`logger`. Code using `SimpleSession` passes the owning model first:

```jo
class MyModel(client: Client)
  view Model

  def name: String = "my-model"
  def provider: String = "my-provider"

  def startTurn(base: Rendered, maxOutputTokens: Int): Model.Session =
    new SimpleSession(this, base, (rendered, tools, interact) =>
      send(client, rendered, tools, interact, maxOutputTokens))
end
```

**Provider streams must end explicitly.** Anthropic rejects a stream without
`message_stop`; OpenAI-compatible chat rejects an empty stream or one without a
finish reason; and the OpenAI and OpenRouter Responses adapters distinguish
completed, incomplete, failed, and error events. A connection that closes before
one of those terminal events is now a model failure instead of a partial reply or
an SDK assertion. Incomplete Responses replies remain ordinary truncated replies.

`TurnContext` now documents its single-turn retention contract. The prompt-cache
and skills guides have been corrected, and the flight-booker example includes
the Jo syntax skill its prompt references. `harpe-caps` and
`harpe-testing-python` have no API changes and move to 0.13.0 with `harpe`.

## 0.12.1 — 2026-09-24

`WebApp.wsgi(output = sink)` now terminates every access-log record with a
newline before passing it to the sink. Raw sinks such as `sys.stdout.write`
therefore preserve the documented one-record-per-line format without requiring
the caller to add a delimiter.

The bundled journal viewer restores its favicon and uses the same mark in the
page header. `harpe-caps` and `harpe-testing-python` have no API changes and move
to 0.12.1 with `harpe`.

## 0.12.0 — 2026-09-24

The first release from the public `typescope/harpe` repository. All three
packages are published as GitHub release assets and discovered by Jo's public
registry. Requires Jo 0.13.5 or later; the manifests use its `0.13` compatibility
line.

**`ContextLogger` is public.** Applications can compose persistent and live
loggers while keeping session context on every entry. `WebApp.wsgi(output =
sink)` optionally writes escaped access log lines to a caller-provided sink;
the default remains quiet.

**Test assertions collect failures with source locations.** `check` and
`checkEquals` receive `testResult`, and the runner reports every failed check
in a scenario. `checkEquals` accepts any type with equality and display
instances. Helpers that call assertions must receive `testResult`; test
callbacks receive it from the runner. Unexpected exceptions still stop the
scenario and are reported alongside earlier assertion failures.

**The test runner separates caller arguments from execution.** `Runner.run`
takes a caller-provided filter and an optional `lanes` value; `-1` selects the
`HARPE_TEST_WORKERS` or available-CPU default. `Runner.runWithArgs` is a
convenience for the conventional first-argument filter. Argument and
environment parsing, terminal styling, and the testing framework's Python
bindings are private implementation details.

`harpe-caps` has no API changes and moves to 0.12.0 with the other packages.
The CLI and templates load runtime prompts from `prompts/SYSTEM.md`, keeping
them separate from contributor instructions in `AGENTS.md`. Template API
migrations and live log viewers follow in a separate PR after registry discovery.

**`Response.static(root, path)` serves the static tree, and is the only builder
that resolves a name a client chose.** It is where `Response.file(root, name)`
was, under a name that says what it serves. `file` and `download` now take a
path the application already holds:

```jo
Response.static(root, path)              // contained, client-named
Response.file(path)                      // a path the app holds, shown
Response.download(path, filename = ...)  // a path the app holds, saved
```

Splitting them puts the containment where the untrusted name is, rather than on
every call. A path built from what a client sent belongs to `static` — `file`
and `download` resolve nothing, and a `path` with no file at it aborts, since
the application named it.

**The type and the name `Response.static` sends both come from the file it
resolved**, where the type came from the real path and the name from the one
asked for. The two could disagree through a symlink inside the root, which was
then served as one type under another name. It is now served under the name it
points at.

**`Route.assets(prefix, root)` serves a directory of files in development.** A
deployment's assets are the proxy's to serve, and this gives a prototype the
same behavior: it reads the tail of its own prefix, where `Route.Prefix` leaves
the handler to count the prefix out by hand, and it reads a path ending in `/`
as the `index.html` beside it, with `/assets/` itself asking for the root's own.
It takes nothing else — no cache rule, since what a deployment caches is the
proxy's to decide, and no body at all.

That rule is the route's, not `Response.static`'s, which answers 404 for a
directory and for an empty path as it did before. It is also purely lexical, so
nothing asks the filesystem what a directory is, and the containment check stays
inside `Response.static`. A site wanting another convention — an extensionless
`.html`, or one page answering every path — writes `Prefix` and its own handler.

**The body limit is `maxReqBody` everywhere.** It names the same thing on every
`Route` constructor, on `WebApp.Fallback`, and on `WebApp` itself, where
`maxRequestBodyBytes` — the largest of them, and the limit to give the server —
now carries the name of the parts it is the maximum of.
`Route.defaultMaxBodyBytes` is `Route.defaultMaxReqBody`. The old names never
said whether they bounded the request or the response.

Note that `WebApp.maxRequestBodyBytes` was itself `WebApp.ceiling` in 0.11, so
an application coming from 0.10 meets this field under a third name. This is the
one it keeps.

**`NoCrossSite` lets a person arrive at a page.** It refused every cross-site
request, which included the GET behind a link, so an application under the
default policy answered 403 to anyone clicking through to it. It now serves a
cross-site GET the browser calls a top-level navigation to a document, and
refuses everything else a page sends: a fetch, an image, a form post, and an
embedding, which asks for `iframe` rather than `document`.

That keeps what the policy is for — a tab open on another site cannot reach a
local application, and CORS would stop it reading a reply but never stop it
sending the request — while letting a link work. An application that wants the
old behavior has no policy for it, since refusing a visit refuses the
application itself.

**`Response.download` takes an optional `filename`.** It is what the browser
saves the file as, and the type is guessed from it. Naming none keeps today's
behavior, the last segment of `path`. Name one where the stored name and the
served name differ — a file stored by hash, or disambiguated against a collision
the way the web template's `uniqueName` does.

Migrating: `file(root, name)` and `static` differ in name only, so a call moves
across unchanged. `download(root, name)` still *compiles*, since `name` fits the
new `filename`, and aborts on the first request with `no file at '<root>'` —
pass `download(root + "/" + name)`, or `static` where the name came from a
client.

## 0.11.0 — 2026-09-21

**The body readers are members of `Request`.** `Request.body()`,
`json()`, `form()`, `query()`, `header()`, `cookie()`, `signedCookie()`,
`bytes()` and `saveTo()` are now `request.body()` and so on. They always read
the request the server bound, so calling them on it says that, where the old
spelling read like a static call that quietly depended on ambient state. The
patterns keep the old form — `Request.Get(path)` matches a value you hand it.

`request.environ` and `bodyTaken` are `private[server]`, since reaching
`wsgi.input` through the environ took the body without the double-read guard
seeing it. Nothing replaces them: a route names the header or parameter it
wants, through `header(name)` and `query(key)`.

**`Application` is now `WebApp`.** The old name was long in exactly the places
it appeared most, which were the nested ones: `WebApp.Fallback`,
`WebApp.CrossSite.Refuse`. `Application.jo` is `WebApp.jo`, and
`import harpe.server.Application` is `import harpe.server.WebApp`.

**`host` is a string, or `WebApp.Loopback`, or `WebApp.AnyHost`.** The
`Host.Policy` union is gone and `Host.Named("agent.example.com")` is now just
`"agent.example.com"`. `AnyHost` is spelled out rather than being `None`,
because it is what turns the DNS-rebinding check off and should say so where it
is written.

A string answers to itself alone. An application reached at a loopback name
says `WebApp.Loopback`, which answers to `localhost`, `127.0.0.1` and `::1`
alike, rather than having a string quietly stand for three.

**`crossSite` has three settings, and a route may claim `OPTIONS`.**
`NoCrossSite` is the default and refuses every cross-site request, the GET
included, which matches the local private application the other defaults
describe. It is stricter than the old `Refuse`, so **a site other pages link to
must now name `NoCrossSiteWrite`** — that is what `Refuse` did, refusing a
cross-site POST, PUT or DELETE while letting the GET behind an inbound link
through. `AnyCrossSite` refuses nothing. A direct visit and the application's
own pages are unaffected under all three, since neither is cross-site.

`Route.Options` joins `Get`, `Post`, `Put` and `Delete`, so an application can
answer a CORS preflight. harpe sends no `Access-Control-*` header of its own —
which origins may call is the application's to decide — and the verb doc no
longer claims `OPTIONS` matches no route, which stopped being true once a route
could claim it.

**`Response.file` drops its `Disposition`, and `Response.download` takes the
other half.** `file(root, name, headers)` is shown in the browser and
`download(root, name, headers)` is saved, where one `file(root, name,
disposition, headers)` did both. A call passing `Response.Inline` no longer
compiles — drop the argument, since inline is what `file` does — and one passing
`Attachment` becomes `download`. The `Disposition` union is private now.

The guessed type also becomes the `Mime` case that spells it rather than an
`Other` carrying a string, so a served `.css` and a route naming `Mime.Css` send
the same header, the `; charset=utf-8` on it included.

**`Router` is now `Route`.** It never routed anything — dispatch lives in
`WebApp` — it just builds the routes an application holds. `Route.Get`,
`Post`, `Put`, `Delete` and `Prefix` are where `Router.*` was, and the type
`Router.Route` is now plain `Route`, a class beside its section the way
`WebApp` is.

**Every handler names the body it accepts, so `WebApp` no longer has a
limit of its own.** `WebApp.maxBodyBytes` is gone. It read as a cap but
behaved as a default, and in practice it was only ever the fallback's limit:
every application in this repo passed no routes at all. The fallback now
carries it, like a route does.

```jo
fallback = WebApp.Fallback(() => agent.page(), maxBodyBytes = 26214400)
```

`fallback` now has a default, so an application whose routes cover everything
names none and takes `WebApp.defaultFallback`: a small bundled 404 page that
reads no body. HTML rather than the JSON `Response.notFound` answers, because
what reaches a path no route claims is usually a browser.
`WebApp.notFound(path)` answers the application's own page at that path
instead, which saves remembering that `Response.html` is a 200.

A route that names no limit takes `Route.defaultMaxBodyBytes`, 1 MiB, rather
than inheriting the application's. `Route.maxBodyBytes` is now always the real
limit, so `0` means "no body at all" at both levels instead of meaning "inherit"
at one and "refuse everything" at the other.

**`WebApp.ceiling` is now `WebApp.maxRequestBodyBytes`**, unchanged in purpose:
the largest limit any handler allows, which is what the server should be given.
The new name says what the number is rather than what shape it has, and matches
the `max_request_body_size` it is written into.

## 0.10.1 — 2026-09-20

Everything below is this release. **Do not use 0.10.0**: it reached the
registry built by an older Jo, whose artifact the current compiler cannot read.
It cannot be withdrawn, so it is noted here instead.

This release also requires **Jo 0.13.4 or later**. `List.prepend` is gone, so
`FileSystem.list` and `PDF.outline` build their lists with `List.builder`, and
the OCR backend is no longer an optional Python dependency — the compiler
collects every import at top level and binds them eagerly, so `rapidocr` and
`onnxruntime` are imported whether or not anything reaches the code that uses
them. Both are in `requirements.txt` now.


**HTTP now lives in `harpe.server`, and an application is a value.** What was
one `harpe.Http` file is ten under `agent/server/`, each owning one side of
the exchange: `Http` is the protocol's vocabulary (`Verb`, `Status`, `Mime`,
`Header`), `Request` is what came in (the class, the ambient `request`, the
patterns, the readers), `Response` is what goes back, `Form` is what a
submitted form carries and `Multipart` the scan that reads one off the wire,
`Util` is what both sides of a cookie share, and `Router`, `Application`,
`Wsgi` and `Serve` declare routes, serve them, write them out, and run a
wsgiref server for harpe's own viewer and tests. What an application chooses
to accept is not the protocol's, so `Host` and `CrossSite` are
`Application`'s. `Http.server`, `Http.quiet` and `Http.app` are gone.

```jo
val application = new Application:
  host = Application.Host.Named("agent.example.com")
  routes = List:
    Router.Get("/api/info", () => agent.info())
    Router.Post("/api/upload", () => agent.upload(), maxBodyBytes = 26214400)
    Router.Prefix("/assets/", () => agent.asset())
  fallback = () => agent.page()

py.module("waitress").create_server:
  application.wsgi()
  max_request_body_size = application.ceiling
```

**Routes are a table, so a route's policy sits with the route.** `Router.Get`,
`Post`, `Put` and `Delete` name an exact path and `Router.Prefix` everything
under one, each carrying its own `maxBodyBytes` — an upload route says so for
itself instead of every route inheriting the largest limit in the application.
`fallback` answers what no route claims, which is the page itself for a
single-page application whose client routes on the path. Two routes claiming one
verb and path abort when the `Application` is built. A path claimed under
another verb answers 405 with `Allow`. An application that would rather dispatch
in a `match` passes no routes and its own match as the `fallback`, using the
`Request.Get`, `Post`, `Put` and `Delete` patterns as before.

**`application.wsgi()` is the seam a deployment binds its server to**, so harpe
installs none. Before a route runs it refuses a verb it does not implement
(501), a path that is not UTF-8 (400), a `Host` the application does not answer
to (400), a cross-site POST, PUT or DELETE (403), and a body over that route's
limit (413). The host check is what stops DNS rebinding from reading a loopback
server, and the cross-site check is Go's `CrossOriginProtection`, which needs no
token. `host` defaults to loopback, so a prototype runs as it is and a
deployment that forgets to name its host is refused rather than quietly served.

**A route answers with a `Response` value rather than writing to WSGI.** Its
type is `() => Response receives request`, where it was `() => py.List`.
`Response` is `Complete(status, headers, body)` or `OnDisk(…)`, and
`Application` is the only code that writes one out, so no route signature
mentions WSGI and `Request.startResponse` is gone. A route's answer can be
inspected, and a wrapper can add to it. The builders are `Response.complete`,
`binary`, `html`, `json`, `file`, `redirect`, `notFound` and
`badRequest`; `Http.Status.Other(code, reason)` carries a status decided at
runtime. Status lines and content types are closed unions rather than strings,
so `"200 0K"` is a typo the compiler refuses, and each type's charset is settled
in one place.

**A response is whole, and nothing holds a connection open.** WSGI pins one
worker thread for a response's whole life, so a route that produced output as
it went would cost a thread for as long as the work took — and how long that is
is exactly what a server cannot know. A page that follows work in progress
polls a cursor instead, which `harpe.observability.Viewer` has always done and
which costs a list slice per poll.

**`Response.file(root, name, disposition)` serves a file under a directory.**
`Inline` is shown in the browser, `Attachment` is saved, which is what a file a
user uploaded wants, since what a browser renders it renders in this
application's origin. `name` is the relative path a client sent. An empty or
absolute name, a `..` segment, a symlink out of `root`, a directory and a
missing file are all the same 404. The type is guessed from the name, with
`; charset=utf-8` appended to the textual ones. `Content-Disposition` names the
file in ASCII and UTF-8, and the response is `no-store`, since what it serves is
the download the request had to be entitled to. The files a page needs are the
proxy's to serve, and to cache.

The file goes out through the server's own `wsgi.file_wrapper`, which may reach
`sendfile` and never copy it through this process, so a response costs a block
rather than the file's size. It is opened when the response is written rather
than when it is built, since a response is a value that may never be sent.

**A response is `no-store` unless its route says otherwise.** `Response.binary`
and `Response.complete` add that rule only when `headers` names no
`Cache-Control`, so a route that may be kept sends its own and no response
carries two. Every response states a rule, one or the other, and a missing
`Cache-Control` carries no meaning, since absence would leave a cache free to
invent a freshness lifetime. A 304 states none, because it updates a stored
response rather than being one, so absence there leaves the rule the client
already holds. Nothing here answers a conditional request: `Status.NotModified`
is vocabulary, and a route that wants a 304 reads `If-None-Match` and answers
on its own terms.

**A builder's extras have defaults.** `headers` comes last and defaults to
`Response.NoHeaders`, so the common call names none: `complete` and `binary`
take `(status, kind, body)`, `html` takes a body, `json` takes a dict and a
`status` for a 201, and `redirect` and `file` take headers for a cookie or a
caching rule riding along. `Response.cookie` and `signedCookie` default to
`secure = true`.

**Request readers answer `Option` rather than a fallback.** `Request.query` is
None for an absent parameter and `Some("")` for an empty one. `Request.json` is
None unless the request says `application/json` and the body is an object, where
it used to answer `{}` for all of those alike. `Request.body` is None for a body
that is not UTF-8, and `Request.bytes` reads it raw. Both are None when less of
the body arrived than `Content-Length` declared, rather than handing back a
truncated prefix that reads as a whole message. A second read of the body in one
request aborts, where it used to come back empty. `Request.header` and
`Request.cookie` read a header and a cookie, the cookie leniently, as browsers
write them. `Request.path` is decoded as UTF-8, where WSGI hands over Latin-1,
so a route matches `/café` as written.

**`Request.saveTo(path)` writes an upload straight to a file**, a block at a
time, and answers how many bytes that was. The readers above hold the whole
body, so a route whose upload belongs on disk should reach for this instead. It
is None in the same cases they are, and leaves nothing at `path` in either, so
None means nothing was stored.

**`Request.form(fileStoreDir)` reads a form in either encoding a browser
sends.** `multipart/form-data` carries files and
`application/x-www-form-urlencoded` cannot, and a route reads both the same way
— which is what it wants, since an HTML form switches to multipart the moment
it grows a file input and a webhook picks whichever it likes. Both answer a
`Form`, whose `files` is empty for the encoding that carries none.

`fileStoreDir` names a directory the route owns, and each file is written there
as the body arrives, under a generated name that cannot collide or escape, with
`Upload` carrying that path beside the name the client sent. A route keeps a
file by renaming it, which costs nothing because it already sits on the route's
own filesystem. It defaults to None, which refuses every file part, so
`Request.form()` reads a form that should carry none and a route that never
considered files cannot be made to write one.

A multipart body is scanned a block at a time and never held whole, so a form
costs one block however large it is, and what a route budgets is that
directory's disk rather than this process's memory. A body that is malformed
or that stops early unlinks every file the scan wrote and answers None, so None
means nothing was stored, as it does for `saveTo`.

**Cookies are written from `Response` and read from `Request`.**
`Response.cookie(name, value, maxAgeSeconds)` builds a `Set-Cookie` that
is always `Path=/`, `HttpOnly` and `SameSite=Lax`. `Response.signedCookie` and
`Request.signedCookie` carry a value a client cannot change: the cookie holds
the value, its expiry and an HMAC-SHA256 over both and the cookie's name, so it
cannot be altered or moved to another name, and the server enforces the expiry
rather than trusting the browser's `Max-Age`. The value is signed, not
encrypted, so a user id belongs there and a secret does not, and nothing signed
this way can be revoked before it expires. Where session state lives, and
whether
any exists, stays the application's.

**Every response carries `X-Content-Type-Options: nosniff`**, and every HTML
response `Content-Security-Policy: frame-ancestors 'self'`, so another site
cannot frame a page and collect a click meant for it. A route that must be
framed
sends a policy of its own, which is kept.

**HEAD is refused with a 501 and no body**, like any verb the application does
not implement, and `Http.Verb.Head` is gone. The refusal carries no body because
waitress writes whatever body it is handed even for a HEAD, which a client
keeping the connection open reads as its next response.

**`harpe.server` serves single-page applications and APIs**: JSON and files
read from disk, where a page is a file. It renders no HTML and escapes
nothing, so there is no form reader — that only makes sense beside the
server-side rendering it does not do. The `Http.Segments` pattern is gone with
it: it split the path inside each case, so twenty routes split twenty times
(328us, against 74us for a whole request). A route that needs the parts of a
path calls `Request.segments(path)` once and matches the list.

The templates pin the previous release and still call the old signatures.
Moving them is part of the release, not of this change.

**`Agent.ask` no longer takes a `transcript`, and the `Transcript` interface is
gone.** The engine writes its turn events to the ambient `logger` like every
other record, so a turn is in the log whether or not anything reads it back.
`NoTranscript` was a default that discarded the conversation while `logger` kept
the diagnostics, and wiring one but not the other left a failed turn with no
input and nothing to detect the half-configuration.

A driver that wants its journal replayable as a conversation still brackets each
turn with `Journal.request` and `Journal.response`, which are unchanged — drop
the `transcript` argument from the `Agent.ask` call and nothing else moves.
`TurnData` is `harpe.turns.TurnData`.

The journal viewer is now something a driver mounts, not a second process you
start. `harpe.observability.ViewLogger` is a `Logger` that retains the last
`capacity` entries in memory and lets them be read back, which gives a
write-only channel a read side, and `harpe.logging.TeeLogger` puts it beside the
durable backend a driver already had rather than in front of it.
`harpe.observability.Viewer` serves that window as one route — `Viewer.respond`
answers with the self-contained page, or with the entries after the cursor the
page polls it back with — so an agent already serving HTTP mounts it at a path
of its own choosing, and one that is not takes `Viewer.start` to bind a port on
a daemon thread, whose `answersTo` defaults to `Application.Host.Loopback` as
`Application`'s own `host` does. The cursor and envelope stay between the page
and the viewer.
An entry is visible the moment it is logged — no flush, no file path to agree
on, no `jo run view` in another terminal.

**`Model.Usage` is now `harpe.metering.Usage`, and it is a record rather than
two
counts.** It carries the `provider` and `model` that were asked and the
`cacheReadTokens` / `cacheWriteTokens` that break `inputTokens` down, alongside
the totals it had, so everything a charge is computed from is in one value — no
joining a log record back to whichever model object happened to be in scope. An
adapter states the facts once and passes the value to both `Reply` and
`harpe.models.logReplied`, which takes a `Usage` rather than six loose
arguments.

**The class owns its record.** `Usage.event` is the name it is logged under,
and `Usage.encode` / `Usage.decode` are the two halves of its codec, in one file
with the class — the arrangement `TurnLog` already used, for the reason it
gives: two hand-written halves that agree only by inspection is how a renamed
key silently costs a reader every record. A driver billing off a stored journal
reads `Usage.decode(entry)` rather than picking six keys out of a dict, so a
counter added later arrives as a field on the value rather than as a key to
learn about. A `Context` still sizes itself on `inputTokens` alone.

The provider's own log events are `harpe.models.ModelLog` — `repliedEvent`,
`failedEvent`, `logReplied`, `logFailed` — a section rather than four loose
`private[harpe]` functions, named for the records it owns the way
`harpe.turns.TurnLog` is. `usageInt` moved to the adapters' `Util`, which is
package-private, since reading a counter off a provider's response is not a
logging concern.

`Logger.logFields(event, fields)` writes a record whose fields are already a
`Map[String, Value]`, which is what a codec has. `log` is now the pair-taking
front door over it, and `TurnLog` and `Usage` stopped assembling an `Entry` by
hand to stamp the time themselves.

**The counts have moved to `harpe.metering.usage`, their own event.**
`harpe.model.replied` keeps `provider` and `model` and says only that an attempt
succeeded — `startswith("harpe.model")` still reads the whole story of a
request, and the record a person reads while debugging is now free to grow a
field without changing the shape an invoice is computed from. Every call you pay
for in tokens writes one `harpe.metering.usage`: a model reply writes it beside
its attempt record, and so does anything else counted the same way — an
embedding, a reranker. Work charged by some other unit takes a name of its own
rather than this one, since a record with no `model` and no tokens is a second
shape under one name. A biller reading `harpe.model.replied` for tokens must
move to the new event; the fields themselves are unchanged.

The package is new: `harpe.metering`. `Usage` belongs to neither the model
interface that carries it, the adapters that produce it, nor the driver that
charges for it — and it is named for what harpe does, which is count what a call
consumed. Pricing it is the driver's, built on top.

`harpe.transcript.serve` and the `[module.view]` block every agent declared to
link it are gone with it. A journal that outlives its process is still a JSONL
file and still `jq`'s job.

`SerialLogger` is gone, and a `Logger` backend is now thread safe by contract.
It was installed only by `Logging.withLogger`, and a driver that binds the
`logger` channel directly — as the CLI agent does — never got it, so the promise
that "backends need not be thread-safe" was already false where a turn's tools
log concurrently. The guarantee moves to the backends, which is where the
knowledge is: `JsonlLogger` locks its file, `ViewLogger` its window, and
`NullLogger`, `TeeLogger` and `ContextLogger` own no state to protect.

That also retires a deadlock. `SerialLogger` held its lock across the wrapped
backend's `logEntry`, so a backend that raised once — a third-party one, which
the docs invite — never released it and every later `log` call blocked forever.
The same shape is fixed in `BrokerApprovals`, which held its lock across a broker
round trip, and in `runCode`, which could fail in `mkdtemp` while holding a
semaphore permit and retire it for the life of the process.

**A scope is now a string, not a `Value`.** `Entry.context` is `List[String]`
and `Logging.withContext` takes one scope string, by convention
`"<dotted key>=<id>"` — `"harpe.turn.id=209b1e14"`, `"harpe.tools.call=call_678b92"`.
What a reader does with context is tell one unit of work from another, which
needs the scope to be an identity; making it a string is what stops a producer
supplying something that is not one. Detail about the unit belongs in the fields
of the records under it, where it is queryable: the tool-call scope carries the
call id and no longer the tool name, which those records already name.

Downstream this deletes rather than simplifies — the viewer's scope-comparison
and label-derivation helpers both collapse to identity, and `jq` gets
`select(.context | index("myapp.session=alpha"))`.

BREAKING, with no migration: journals written before this carry object scopes,
so they will not resume and their scopes render as raw JSON in the viewer.

The page groups by structure alone. A record's `context` is its scope chain
innermost-first, so reversed it is the path from the root, and a lane is a path
prefix: the leftmost is every record in arrival order, and clicking a scope opens
a lane holding that scope and everything nested under it — `all › session › turn
› tool call`. No event name, no scope key and no record's position decides what a
lane contains, so a producer can invent scopes and they nest correctly without
the viewer learning about them. Concurrent conversations are handled by narrowing
and nesting by drilling, so neither needs a rule.

Opening a context never closes another: the lanes are a tree laid out as a grid,
a branch to a row and a depth to a column, with the root spanning them all.
Drilling grows a row rightward and opening something off that path starts a row
below it, so two deep contexts — one session's turn beside another's — stay
comparable. Re-clicking a context that is already open highlights it instead.

That replaces the turn cards, their outcome badges, and the bracket pairing
behind them. What remains of content knowledge is presentation that falls back —
a message renders as speech, anything else as its fields — and none of it decides
where a record goes. The viewer is therefore useful against any journal whose
records carry scopes, not only an agent's.

Following keeps its place. A render replaces the whole grid, so each lane's
scroll position was lost every poll and `follow` re-pinned all of them to the
end — a lane scrolled back through was dragged to the bottom a second later, and
a lane opened by drilling showed the end of that context rather than its start.
Positions now survive a render: a lane resumes following only once it is back at
the end, and a newly opened lane begins at the start of the context asked for.

A field whose value is a tree renders as a tree rather than as JSON text: a line
per entry, indented by depth, each branch showing what it holds (`{4}`, `[2]`)
and opening on demand. Pretty-printed JSON gave a small map and a deep tree the
same shape and turned one nested field into thirty lines of braces. Clipping is
now measured on the text a reader sees rather than on the markup, which had been
truncating records that fit — a `runCode` record of 496 rendered characters was
being cut because its markup ran to 942.

Every row carries a `{...}` button, revealed on hover, that opens the record as
the server sent it together with the path it sits at — which is the whole of what
decides the lanes it appears in.

`harpe.observability.test` serves a seeded journal for looking at the viewer by
hand — a plain exchange, two interleaved sessions, and a lane of deliberate
extremes — reached by a module declaring no sources of its own, which is what
`jo run viewer` is here. It drives `Journal`, `TurnLog` and `Logging.withContext`
rather than writing JSON, so the seed cannot drift from the format.

A record's `context` is now stored OUTERMOST FIRST — it is the path from the
root, written the direction paths are written, so the stored order is the order
the lanes and chips read in. `ContextLogger` prepends where it appended, and
`TurnLog.innerTurn`/`outerTurn` swap ends. Journals written before this have
their context reversed.

The framework binds nothing on its own: whether to expose a journal, where, and
to whom is the driver's call, since the page has no authentication and carries
whole conversations. The CLI agent serves it only when `JOURNAL_PORT` is set,
and builds the tee only then, so an unwatched run keeps no second copy.

The CLI agent's `runBash` records what it ran: `harpe.tools.runBash.ran` carries
the `command`, `exitCode`, `runSeconds` and `output`, and
`harpe.tools.runBash.timedOut` the `command` and the cap that stopped it. It is
the least confined thing the agent can do and it was logging nothing, so a shell
command was only ever prose inside a tool result. A command the user refused
still records nothing, because nothing ran.

**Templates**: `templates/` still pins the previous release, so `web` and
`telegram` keep their `[module.view]` block for now. Retargeting them (RELEASE.md
step 8) means dropping that block, teeing each session's `JsonlLogger` with a
`ViewLogger`, and mounting the two routes behind a switch of the driver's own.

The agent templates come back from `typescope/agents`, with that repository's
history, and live under `templates/`. `jo-templates.jsonl` at the root names
them, so `jo new --template typescope/harpe:web` replaces
`typescope/agents:web`.

They keep the pin that made the split worth making: every manifest under
`templates/` resolves a published release rather than the sources beside it, so
an API change on `main` still does not have to be made in five applications at
once. What goes away is the two-repository tax — an agent and the tutorial that
documents it now change in one pull request, and `cli/` is no longer mirrored
across a repository boundary at each release.

`cli` is no longer offered as a template. It stays in `cli/`, built from these
sources, as the framework's end-to-end test subject, and its tutorial is
removed. That leaves five.

`smart-logistics` is not among them. It lives in
[typescope/smart-logistics](https://github.com/typescope/smart-logistics),
carrying the history it had here, and is cloned rather than created with `jo
new`, so `typescope/harpe:smart-logistics` is no longer a template ref. Its case
study stays in these docs.

Their checks run in a `Templates` workflow that fires only on a pull request
touching `templates/`. It is deliberately not the release gate — RELEASE.md
step 8 retargets the pins after publication, now as a pull request against this
repository.

The documentation gains a **Case Studies** section. The PR review and flight
booking pages move there from Tutorials, keeping their old URLs as redirects,
and `smart-logistics` gets the page it did not have. A tutorial teaches a piece
of the framework in order. A case study leads with a problem, says why a
conventional sandbox or a prompt instruction does not solve it, and shows the
finished application — so the two are no longer competing for one section.

## 0.9.0 — 2026-09-01

Ninth developer-preview release. It publishes the test framework as a package of
its own, `harpe-testing`, and moves the agent templates out to
[typescope/agents](https://github.com/typescope/agents), leaving this repository
the framework and one CLI agent. In the runtime it simplifies the approvals API
and fixes how a reply the token limit cut off is read.

### harpe-caps 0.9.0

No changes. The capability interfaces are identical to 0.8.0. The version moves
with `harpe` so applications can keep one constraint for both packages.

### harpe 0.9.0

Breaking changes:

- `Approvals.Request` is removed. `Approvals.request` and `Interact.approve`
  take `title` and `detail` directly, so a caller writes
  `interact.approve(title, detail)` rather than wrapping two strings in a class
  first. Custom `Interact` and `Approvals` implementations need their signatures
  updated to match.

New:

- `models.anthropic(..., baseUrl = ...)` points the client at an endpoint other
  than `https://api.anthropic.com`, which is what a gateway or a local proxy
  needs.

Fixed:

- A reply the token limit cut off is no longer lost to a JSON error. OpenAI
  Responses, OpenAI-compatible Chat Completions, and OpenRouter now test for
  truncation before they parse tool calls, because the last call of a cut-off
  reply carries arguments that stop mid-JSON — the very reply that branch
  exists to handle.

- A streamed Chat Completions reply is read from the accumulated snapshot
  instead of `get_final_completion()`. That helper promises a fully parsed
  result and so refuses a truncated one, while this adapter parses the raw
  message itself.

- A call to a tool that does not exist reports `success = false` instead of
  passing an error message off as a successful outcome.

- The optional OCR backend follows RapidOCR to the `rapidocr` package and its
  separate `onnxruntime` engine. The old `rapidocr-onnxruntime` distribution
  held the environment below Python 3.13.

### harpe-testing 0.9.0

The test framework — the suite tree, the runner, and the assertions — published
as a package so that a project outside this repository can declare a test module
against it. It depends on nothing, not even `harpe`. Nothing in it knows what an
agent is. Its nine host calls are bound in its own platform module rather than
borrowed from `harpe.ffi`, which is what keeps it free-standing.

Version 0.8.0 was published without notes. Relative to it:

- A suite declared `parallel = true` tells the runner its direct children may
  run at once. The runner turns such a suite into one pool of work items, a
  nested parallel suite flattens into the same pool, and a serial child stays a
  single item, which is what keeps its subtree ordered. Reporting stays in
  declaration order either way.

- A suite rejects two children that share a name, so a filter naming a test
  always selects one test.

## 0.8.0 — 2026-08-28

Eighth developer-preview release. It makes streaming a first-class part of a
turn and lets context strategies compact between tool rounds, while preserving
the logical turn. It also tightens several names and interfaces introduced in
the previous previews.

### harpe-caps 0.8.0

No changes. The capability interfaces are identical to 0.7.0; the version moves
with `harpe` so applications can keep one constraint for both packages.

### harpe 0.8.0

Breaking changes:

- `Context` now models the turn lifecycle directly. `mark`, `render`, and
  `rollback` are replaced by `beginTurn`, `compact`, `commitTurn`, and
  `abortTurn`. `compact` returns `Context.Result`, containing the rendered
  snapshot and whether the provider session must be restarted. Custom context
  strategies need to implement this new interface.

- `Model.Session.reply` takes the active `Interact` as its third argument. A
  provider uses it to emit streaming events and observe cancellation. The
  callback accepted by `Model.SimpleSession` gains the same argument.

- `Tool.RunOutcome` is renamed to `Tool.ToolOutcome`. Its `attachments`
  argument now defaults to an empty list, so ordinary text-only outcomes need
  only `result` and `summary`.

- `Interact.approve` no longer takes an ID. Correlation belongs to the
  interaction implementation, so callers pass only the approval request.

- The `compatible` switch is removed from `models.openai`. Portable Chat
  Completions providers are now constructed explicitly with
  `models.openai.compatible(...)`.

New:

- OpenAI Responses, OpenAI-compatible Chat Completions, Anthropic, and
  OpenRouter stream assistant text through `TurnEvent.AssistantChunk`.
  `AssistantStreamReset` tells a UI to discard provisional chunks when a model
  request is retried.

- Context strategies may compact at any model-call boundary, including between
  tool rounds. `TurnContext` is available for sessions that retain only the
  active turn.

- `models.openai(..., store = false)` supports stateless Responses calls while
  preserving encrypted reasoning and tool-loop state locally.

- Provider `Retry-After` headers are honored through the new
  `Model.RetryAfter` result instead of being replaced by the default backoff.

## 0.7.0 — 2026-08-25

Seventh developer-preview release. It is a context-parameter pass: the two
values the framework used to pass ambiently — the interaction channel and the
logger — become ordinary arguments, so what a turn and a tool handler receive is
visible in their signatures. A driver written against 0.6.0 needs the changes
listed below, all of which are mechanical.

The turn engine, the context strategies, the transcript, and the sandbox behave
exactly as in 0.6.0. The one behavioural change is that a reply's token budget is
now the caller's to set.

### harpe-caps 0.7.0

No changes. The capability interfaces are identical to 0.6.0 — the version moves
with `harpe` so a driver pins one constraint for both.

### harpe 0.7.0

Breaking changes:

- `interact` is an ordinary parameter of `Agent.ask` rather than an ambient
  context parameter, and `param interact` is gone from `harpe.Interact`. A
  driver that opened a turn with

  ```jo
  with interact = channel in
    Agent.ask:
      prompt
      brain = brain
  ```

  now passes the channel by name:

  ```jo
  Agent.ask:
    prompt
    brain = brain
    interact = channel
  ```

  `Interact.unattended` remains the default, so a turn with nobody watching is
  still `Agent.ask("hello")`.

- `Tool.Handler` is `(ToolInput, Interact) => RunOutcome receives logger`. The
  turn hands the selected handler its own channel, which is what lets a driver
  keep building one `Toolset` per session. A handler that ignores it names the
  parameter `_`:

  ```jo
  Toolset.of: spec, (i: ToolInput, _: Interact) => run(i["fileName"])
  ```

  `Tool.runSafely` takes the channel as a fourth argument for the same reason.

- `param logger: Logger` has no default. Every entry point binds one, and work
  that intentionally records nothing binds `Logging.discard` explicitly rather
  than relying on it being the fallback. `param resources: Resources`, which the
  transcript viewer reads, loses its default on the same grounds.

- `Model.startTurn` is `startTurn(base: Rendered, maxOutputTokens: Int)`. An
  implementation renders the bound as whatever its provider calls the limit, and
  one with no such notion ignores it. The shipped models stop hardcoding it.

- `RunCodeTool.run` takes `interact: Interact = Interact.unattended` after
  `guestEnv`. `RunCodeTool.toolset(...)` is unchanged — it wires the handler for
  you.

- `Journal.turn(data, work)` is removed. Open and close the bracket with
  `request` and `response` directly, which is what a driver whose two halves ran
  on different threads already did:

  ```jo
  journal.request(Journal.payload("text" ~ userInput))
  val turn = Agent.ask(...)
  journal.response(Journal.payload("delivered" ~ delivered))
  ```

  An unclosed bracket is still a fragment, and `records` yields nothing for it.

- `Broker`, `Broker.Client`, and `Frame` are `private[harpe]`. They are the
  host/guest wire protocol, not a surface to build on. `BrokerApprovals` takes
  the socket path rather than a live client, so the private type does not appear
  in a signature the sandbox runtime can see.

New:

- `Agent.ask` takes `maxOutputTokens: Int = 8192`, bounding what the model may
  produce in a single reply. It is fixed for the turn — every round of the tool
  loop is sent with the same bound — and joins `maxToolRounds` and `maxRetries`
  as a budget the caller sets without building a second `Model`. It replaces the
  8096 the OpenAI and OpenRouter backends hardcoded.

## 0.6.0 — 2026-08-23

Sixth developer-preview release. It is a naming and layering pass: the framework
stops assuming where an agent keeps its files, the FFI layer stops using
namespaces as module aliases, and types that were loose at the package root move
under the section that owns them. A driver written against 0.5.0 needs the
changes listed below, all of which are mechanical.

Nothing here changes what an agent *does*. The turn engine, the context
strategies, the transcript, and the sandbox behave exactly as in 0.5.0.

### harpe-caps 0.6.0

Breaking changes:

- The loose record types now live in the section of the capability that returns
  them: `DirEntry` and `FileInfo` under `FileSystem`, `Heading` and
  `PageContent` under `PDF`, `WordHeading` under `Word`, `SheetSize` under
  `Workbook`, and `ImageSize` under `Image`. A guest program written against
  0.5.0 renames its references — `Heading(...)` becomes `PDF.Heading(...)`.

- `MediaProvider`, the `media` param, and the `Media` record are removed. They
  were the pre-`fs` way to hand a guest one file, and nothing has used them since
  `FileSystem` gained document opening. Guests read files through `fs`.

### harpe 0.6.0

Breaking changes:

- `Workspace` and the `workspace` param are gone, with nothing replacing them in
  the framework. Where an agent keeps `sandbox/`, `skills/`, `data/`, and
  `logs/` is that application's convention, not Harpe's, and every built-in tool
  already takes the directory it works in as an ordinary argument. A driver that
  wants one root resolved once declares its own context parameter:

  ```jo
  param appHome: String

  def main(): Unit receives stdout =
    with appHome = os.path.abspath(".") in serve()
  ```

  `workspace.sandboxDir` becomes `os.path.join(appHome, "sandbox")`,
  `workspace.read("AGENT.md")` becomes `File.read(...)`, and so on. The shipped
  drivers show the pattern; `templates/hello` skips the parameter entirely and
  resolves paths against its own directory.

- `Defaults.model()` is now `Model.default()`, and the `Defaults` section is
  gone. The env-var contract (`OPENAI_API_KEY` / `OPENROUTER_API_KEY` /
  `ANTHROPIC_API_KEY`, `MODEL`, `OPENAI_BASE_URL`) is unchanged.

- `runCodeTool(...)` is removed. `RunCodeTool(...)` was always available — a
  class carries its own factory — and it now holds the defaults and the
  `run.sh` check the function existed to add. Call sites change only in case.

- The FFI layer is one namespace. Each `harpe.ffi.<module>` namespace of
  forwarding functions is now an `@py.interop` interface plus one binding in
  `harpe.ffi`, so the declarations carry Python's own names and signatures and
  no bodies to keep in sync. `import harpe.ffi.os` still yields `os.path.join`,
  but members that were Jo-shaped moved out (below), and a few take Python's
  spelling now: `secrets.tokenHex(nbytes = 8)` is `secrets.token_hex(8)`,
  `sys.stdoutWrite(s)` is `sys.stdout.write(s)`.

- Everything in `harpe.ffi` that was not a faithful binding moved to
  `harpe.util`, grouped by what it is for:

  | 0.5.0 | 0.6.0 |
  |---|---|
  | `file.read` / `write` / `exists` | `File.read` / `write` / `exists` |
  | `os.makedirs` | `File.ensureDir` |
  | `os.extname`, `os.walk` | `File.extname`, `File.walk` |
  | `mimetypes.guessType` | `File.mimeType` |
  | `subprocess.runCapped` | `Process.runCapped` |
  | `subprocess.guestEnv` | `Process.guestEnv` |
  | `dotenv.load` | `Process.loadDotenv` |
  | `signal.onSigint` / `shutdownOnSigint` | `Process.onSigint` / `shutdownOnSigint` |
  | `threading.thread` | `Process.daemon` |
  | `time.now` / `toRfc3339` / `fromRfc3339` | `Clock.now` / `toRfc3339` / `fromRfc3339` |
  | `terminal.*` | `Terminal.*` |
  | `text.stripAnsi` | `Terminal.stripAnsi` |
  | `hashlib.sha256Hex` | `Digest.sha256Hex` |

  `Digest`, `UnixSocket`, and `util.truncate` are `private[harpe]`: they are
  framework plumbing with no third-party use. `File`, `Process`, `Clock`, and
  `Terminal` are public.

- Loose types move under the section that owns them, mirroring the caps change:
  `AnthropicCache` is `Anthropic.Cache`, `ApprovalRequest` and the
  `ApprovalDecision` union are `Approvals.Request` and `Approvals.*`, `IntVal`
  and `BoolVal` are `Value.IntVal` and `Value.BoolVal`, `valueToJson` and
  `valueFromJson` are `Value.toJson` and `Value.fromJson`, `BrokerClient` is
  `Broker.Client`, and the `TurnEvent` / `TurnResult` unions gain sections of
  the same name. `Context.NoHistory` is `Context.noHistory`.

New:

- `Tool.RunOutcome` and `Tool.ToolResult` carry `success`, defaulting to `true`.
  It is for code, not for the model: a handler that refuses a call explains
  itself in `result` and sets `success = false`, and a driver reading its own
  output back off the finished turn can tell a refusal from work done. Nothing
  is sent to the provider for it, and it rides into the transcript, so a
  reloaded turn knows which of its calls were refused. See
  [Tools](https://harpe.jo-lang.org/concepts/tools/).

- `Entry.readJsonl(path)` reads a JSONL log back into `Entry` values — the
  missing half of `JsonlLogger`. It is strict: a missing file raises, because
  what an absent journal means is the caller's to decide. A driver reading it as
  "this session has not spoken yet" checks `File.exists` first.

## 0.5.0 — 2026-08-21

Fifth developer-preview release. It separates the *transcript* — the conversation
a user had — from the *log* of everything that happened, and removes two
abstractions the framework had no business fixing. A driver written against 0.4.0
needs the changes listed below.

0.4.0 wrote conversation records through a `Transcript` section wired to the
ambient logger, and every turn the engine ran produced them — a subagent's, a
background job's, a script's. Nothing distinguished those from the user's own
turns, so a page rendering "the conversation" was rendering whatever had passed
through the process. A turn is now part of the transcript because a driver
bracketed it, and both the page and the model's resumed history derive from that
same gate.

### harpe-caps 0.5.0

- No changes. The capability interfaces are identical to 0.4.0. The version moves
  with `harpe` so the two packages a project depends on always carry the same
  number — a mismatched pair reads like a mistake even when it is correct.

### harpe 0.5.0

Breaking changes:

- `Agent.runTurn` is now `Agent.ask`, and takes the message and its attachments
  rather than a `UserInput`:

  ```jo
  Agent.ask("what is on this chart?", ["reports/q3.png"], brain = brain, tools = tools)
  ```

  `attachments` are paths; their name, size, and mime type are read off disk.
  `Model.stringInput` is gone with the coercion it existed for. Note the
  parameter order — `attachments` is second, so calls that passed `brain`
  positionally must now name it.

- `Transcript` is an interface, and the framework's implementation is `Journal`.
  It declares only what the engine calls — `start`, `append`, `commit`,
  `interrupted`, `failed` — and an application that keeps conversations in a
  database implements it instead. `Agent.ask` takes a `transcript` parameter,
  defaulting to `Transcript.NoTranscript`.

  The reading side moved with it: `Transcript.turns` is gone, and
  `Transcript.records`/`fromEntries` are now `Journal.records`/`fromEntries`.
  `TurnRecord` is `Journal.TurnRecord`, and carries `(request, response, data)`
  with no id — a journal holds one conversation whose turns pair in order.

- A turn only enters the transcript if a driver brackets it. `Journal.turn(data,
  work)` writes the opening record, runs the turn, and writes the closing one
  from what the work returns; `request`/`response` write the halves separately
  where they cannot share a call. Both payloads are opaque `Value`s the driver
  defines and parses. Turns without a bracket stay in the log and appear in
  neither the transcript nor the resumed history.

- `Attachment` loses `inline`. Attaching a file now *is* the decision to show it
  to the model. A driver that wants the model merely told about a file names it
  in the message text — `Model.userContent` builds that manifest — which is what
  the web and Telegram drivers do, so an upload costs nothing until the agent
  reaches for it.

- `Memory` and `MemoryTools` are removed. Working memory was a second way to
  persist state next to a filesystem the agent already has. An agent that needs
  it keeps a notes file and maintains it with `fs`; a driver that wants those
  notes in front of the model renders them from its own `Context`.

- `Rendered` loses `transient`. Every provider rendered it as one trailing user
  message, which a `Context` can append to `messages` itself. `FullContext`,
  `WindowedContext`, and `SummarizingContext` all take `(baseSystem, initial)`
  now, with `SummarizingContext`'s knobs following.

- Model history derives from the transcript. `Journal.fromEntries` folds only
  bracketed turns, so what the model resumes with and what the page shows cannot
  disagree — and a subagent sharing a session's log can no longer splice its
  conversation into the parent's history.

Added:

- `Http` — WSGI plumbing shared by anything harpe serves: an ambient `Request`,
  verb and path patterns (`Http.Get`, `Http.Post`, `Http.Segments`), body and
  query readers, response helpers, and a threaded `Http.server`. The web driver
  is built on it.

- A journal viewer. Declare a module linking `harpe.transcript.serve` and run
  `jo run view -- logs/sessions/<session>.jsonl` for a live browser view of one
  session: turns as cards with their outcome, machinery shown outside them, and
  filtering. It binds `127.0.0.1` and has no authentication.

Fixed:

- Web returned `500` on an empty or malformed request body across seven
  endpoints. `Http.readJson` yields an empty object instead, so each handler's
  own validation answers.

- Web routes that never checked the method — `POST /api/info` and `GET
  /api/message` both used to succeed — now match on verb and path together.

Migration:

Two things are not handled for you. Sessions recorded by 0.4.0 have no brackets,
so they render as empty history and resume cold; convert them or accept the
break. And `.memory.json` files are no longer read by anything.

## 0.4.0 — 2026-08-20

Fourth developer-preview release. It removes the `Agent` class and wires a
tool's spec to the code behind it, so a driver written against 0.3.0 needs the
changes listed below.

0.3.0 split a tool in two and asked the driver to carry both halves: a
`List[Tool]` of specs the model was offered, and a separate `Map[String,
Handler]` the engine dispatched on. That made every driver name its tool groups
twice, and left "every spec has a handler" as a rule the engine checked at run
time. A `Toolset` holds the pair as one entry, built where the tool is declared.

### harpe-caps 0.4.0

- No changes. The capability interfaces are identical to 0.3.0. The version
  moves with `harpe` so the two packages a project depends on always carry the
  same number — a mismatched pair reads like a mistake even when it is correct.

### harpe 0.4.0

Breaking changes:

- `Agent` is a section, not a class. An agent is not one component but the way a
  model, its tools, and its context are coordinated for a turn, so there is
  nothing left to instantiate. `new Agent(brain, tools, context)` followed by
  `agent.runTurn(...)` becomes a single `Agent.runTurn(...)`, and every input is
  a parameter with a default:

  ```jo
  val tools = MemoryTools.toolset(store) ++ runCode.toolset()

  Agent.runTurn:
    input
    brain
    tools
    context
    maxToolRounds = 10
    maxRetries = 2
  ```

  The plainest turn is now `Agent.runTurn("hello")`.

- `Toolset` replaces the `tools: List[Tool]` and `handlers: Map[String,
  Handler]` argument pair. A `Toolset` maps each name to its spec and its
  handler together, and drivers join what each tool contributes with `++`.
  Wiring one name twice aborts as the toolset is built, rather than silently
  keeping one of the two. Because no spec can be offered without a handler, the
  engine's run-time check that every tool was wired is gone.
- Each shipped tool contributes its own wiring, so a driver no longer repeats
  the argument names the model fills in. `MemoryTools.toolset(store)`,
  `SkillTools.toolset(dir)`, `UploadMediaTool.toolset(dataDir)`, and
  `runCode.toolset(guestEnv)` each return a `Toolset`.
- The stateless shipped tools are sections rather than classes. `new
  MemoryTools(store)` and `new SkillTools(dir)` are gone, and their verbs take
  what they work on as an argument — `MemoryTools.read(store, key)`,
  `SkillTools.search(dir, query)`. `runCodeTool(...)` still returns a
  `RunCodeTool`, which owns its build semaphore and sandbox directory.
- `Model.Message.UserText` is renamed `UserInput`, matching the `input`
  parameter it is passed as. A transcript written by 0.3.0 reads back unchanged
  — only the Jo constructor name moves.
- `runTurn`'s `input` coerces from a plain string, so a driver with no file
  support writes `Agent.runTurn(text)` instead of `UserText(text, [])`. A driver
  that accepts uploads builds the `UserInput` itself, with the attachments it
  saved.

Other changes:

- `param interact` defaults to `Interact.unattended` and `param logger` to
  `Logging.discard`. A turn with neither bound runs with nobody watching and
  nothing recorded, rather than failing on an unbound parameter. A driver with a
  user to answer to still binds its own.
- `runTurn`'s `context` defaults to `NoHistory`, a fresh context that holds the
  turn it is given and is discarded when the turn ends. A session that should
  remember keeps a real strategy alive across turns.
- The agent, tools, logging, media, memory, and skills guides and the tutorial
  are revised for the merged toolset, and the design doc records why the spec
  and its handler are kept together.

This release remains a developer preview, with the same guidance as 0.1.0 on
irreversible actions.

## 0.3.0 — 2026-08-19

Third developer-preview release. It separates a tool's description from its
execution, so a driver written against 0.2.0 needs the changes listed below.

A tool used to be one object holding both what the model is offered and the code
that runs. Those two things have different lifetimes: a description is timeless,
while an executor belongs to one turn, one session, one data directory. Bundling
them meant contextual values had to reach a long-lived object through an untyped
string map. `Tool` is now the description alone, and a driver wires each name to
a handler for each turn.

### harpe-caps 0.3.0

- No changes. The capability interfaces are identical to 0.2.0. The version
  moves with `harpe` so the two packages a project depends on always carry the
  same number — a mismatched pair reads like a mistake even when it is correct.

### harpe 0.3.0

Breaking changes:

- `Tool` is an interface describing a spec — `name`, `description`, `params` —
  and no longer carries `run`. What runs is a `Handler`, a
  `ToolInput => RunOutcome receives logger, interact` that the driver supplies:

  ```jo
  val handlers: Map[String, Handler] = Map:
    runCode.name        ~ (i => runCode.run(i["code"]))
    upload.name         ~ (i => upload.show(i["fileName"], dataDir))
    mem.updateSpec.name ~ (i => mem.update(i["key"], i["value"]))

  agent.runTurn(userMsg, handlers, maxToolRounds = 50, maxRetries = 4)
  ```

- `Agent.runTurn` takes that map and no longer takes an `Interact` argument. The
  driver binds the channel around the call instead — `with interact = channel in
  agent.runTurn(...)`. A spec with no route aborts the turn before the model is
  called, rather than surfacing mid-turn as an unknown tool.
- `param currentInteract` is renamed `interact`, and the engine no longer
  rebinds it around each tool call. One name, one binding, held for the turn.
- `CallContext` and `param callContext` are removed. `runCode` takes the guest
  environment as an argument — `run(code, guestEnv)`, defaulting to none — and a
  tool that needs the session's data directory receives it from its route.
- `Model.Attachment` gains `path`, where the file's bytes live. Nothing below
  the driver is told a data directory any more: `Model.Session.reply` drops
  `receives callContext`, and `readInlineBase64` takes a path.
- `Tool.RunOutcome.media` and `Tool.ToolResult.media` are renamed `attachments`,
  matching `Model.UserText`, which already called a `List[Attachment]` by that
  name. A tool result serializes them under `"attachments"` as well. A
  transcript written by 0.2.0 reads a tool result's attachments back as empty,
  which does not affect rendering — a past tool result is never re-inlined.
- `Defaults.tools` is removed. A driver constructs the tools its agent needs, so
  the whole surface is readable in one place.
- The shipped tools are objects rather than `List[Tool]` factories.
  `runCodeTool(...)` returns a `RunCodeTool` and `uploadMediaTool()` an
  `UploadMediaTool`, each a spec with typed methods. `skillTools(dir)` and
  `memoryTools(store)` become `new SkillTools(dir)` and `new MemoryTools(store)`,
  which offer `specs` for the agent plus one method per verb for the routes.
- `Tool.runSafely(name, handler, input)` replaces `runSafely(tool, input)`. The
  engine still wraps every route in it, so a driver's wiring cannot take a turn
  down.

Other changes:

- `Tool.ToolInput.get(key)` reads a string argument, so a route can index its
  input: `i => runCode.run(i["code"])`.
- The shipped tools are written as classes, each holding its own configuration —
  `runCode`'s build semaphore, a skills directory, a memory store — so one
  instance serves every session and per-turn values arrive as arguments.
- The tools, media, models, agent, memory, skills, logging, and structured
  output guides are revised for the split, and the tutorial shows both wiring
  sites.

This release remains a developer preview, with the same guidance as 0.1.0 on
irreversible actions.

## 0.2.0 — 2026-08-17

Second developer-preview release. It reshapes how a turn is returned, so a
driver written against 0.1.0 needs the changes listed below.

### harpe-caps 0.2.0

- Documentation only. The capability interfaces are unchanged from 0.1.0.

### harpe 0.2.0

Breaking changes:

- `Agent.runTurn` returns `TurnData` instead of `TurnResult`. A `TurnData`
  carries the user message, the messages the turn produced, and how it ended,
  so a live turn and one replayed by `Transcript.turns` are the same value.
  Render a finished turn with `TurnData.text`, or use `TurnData.finalText` for
  the closing reply alone when the earlier parts have already been shown.
- `TurnResult.Answered(text)` becomes `TurnResult.Success`, which carries
  nothing. The assistant text lives on the surrounding `TurnData`.
- `Defaults.checkAgentDir` is removed. Checking that the process starts in an
  agent working directory is a driver concern, not a framework one.
- `Defaults.model()` no longer reads the `PROMPT_CACHE` environment variable.
  It fixes Anthropic's prompt cache to the default five-minute policy. An agent
  wanting another policy calls `anthropic(...)` itself.

Other changes:

- OpenAI requests carry a `prompt_cache_key` derived from the system prompt,
  which gpt-5.6 and later need to stay on the reliable prefix-matching path.
- Usage accounting reports `inputTokens` as the total input the provider
  processed, cached tokens included, so the number means the same thing on
  every provider. The `harpe.model` log event gains `cacheReadTokens` and
  `cacheWriteTokens`, which break that total down.
- New prompt caching guide, a documentation home page, and revised billing,
  logging, models, and structured output guides.

This release remains a developer preview, with the same guidance as 0.1.0 on
irreversible actions.

## 0.1.0 — 2026-08-05

Initial developer-preview release of Harpe, a typed, capability-constrained
agent framework for Jo.

### harpe-caps 0.1.0

- Pure Jo capability interfaces for files, paths, documents, workbooks, images,
  OCR, PDFs, media, and binary data.
- A sandbox-safe API surface with no FFI dependency.

### harpe 0.1.0

- Core agent loop with OpenAI, Anthropic, and OpenRouter model support.
- Compile-time capability restriction for model-generated Jo programs.
- Sandboxed task execution with trusted host-side capability implementations.
- Context compaction, persistent sessions, memory, logging, tools, skills, and
  media handling.
- CLI, web, Telegram, and minimal learning-agent applications.
- File, document, spreadsheet, image, OCR, and PDF capabilities.

This release is intended for developer preview. Applications performing
irreversible actions should keep those actions read-only, queued, or protected
by trusted approval code.
