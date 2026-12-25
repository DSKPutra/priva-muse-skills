# Express audit detection detail

Companion to `javascript-express-web-server-security.md`. Open this during an active audit, or when a rule in the main spec needs its insecure patterns, grep targets, and expanded fixes. Rule IDs and severities match the main spec.

Always confirm before reporting: data origin (untrusted vs trusted), sink type (HTML/template, SQL/NoSQL, subprocess, filesystem, redirect, outbound HTTP), protective controls present (validation, allowlists, middleware, proxy config, header policies), and whether protection lives at the edge (reverse proxy, gateway, WAF, CDN) rather than in app code. If it might exist in infrastructure, report "not visible in app code; verify at runtime/config."

## Input, redirect, headers, fingerprinting

**EXPRESS-INPUT-001 (High).** Insecure: passing `req.query`/`req.params`/`req.body` directly into DB/query builders, redirects, filesystem paths, or templates; assuming `req.query.foo` is always a string. Detect: trace untrusted-to-sink flows (request → `res.redirect`, SQL, `sendFile`, `child_process`, template render, outbound fetch); search direct `req.query.*`/`req.body.*`/`req.params.*` in sensitive calls. Fix: schema validation (zod/joi/express-validator) at route boundaries; normalize types (force IDs to integers, reject arrays when a scalar is expected).

**EXPRESS-REDIRECT-001 (Medium).** Insecure: `res.redirect(req.query.next)`, `res.redirect(req.body.url)`, `res.location(...)` on untrusted URLs. Detect: search `res.redirect(`/`res.location(`, trace the target's source; look for params named `next`, `redirect`, `return`, `url`. Fix: relative paths only (start with `/`, disallow `//`, backslashes, encoded variants); cross-domain only via exact-host allowlist with `https`; safe default on failure. Keep Express updated — CVE-2024-29041 was an open-redirect issue in some versions.

**EXPRESS-HEADERS-001 (Medium).** Insecure: no security headers in app code and no evidence at the edge; CSP missing where user content is displayed; framing headers allowing clickjacking. Detect: search `helmet(`, check whether CSP is configured or disabled; search `res.setHeader(`/`res.set(`; if absent in app, check nginx/CDN config before flagging. Fix: `helmet()` early in middleware; configure CSP `contentSecurityPolicy` (script-src matters most; other directives can generally be omitted for ease of development), frame protection (`frameguard` or CSP `frame-ancestors`), `noSniff`.

**EXPRESS-FINGERPRINT-001 (Low).** Insecure: default `X-Powered-By: Express`; default 404/error responses in production. Detect: search `app.disable('x-powered-by')`; check middleware tail for custom 404 (`app.use((req,res)=>...)`) and error handler (`app.use((err,req,res,next)=>...)`); check `NODE_ENV`. Fix: disable the header, add both handlers, log server-side, generic client messages.

## Cookies, sessions, CSRF, CORS, proxy

**EXPRESS-COOKIE-001 (Medium).** Insecure: auth/session cookies without `HttpOnly`; without `Secure` on production HTTPS; `SameSite=None` plus cookie-authenticated state-changing endpoints without CSRF protection. Detect: search `res.cookie(`, `Set-Cookie`, `cookie: { ... }`, `express-session`, `cookie-session`; verify flags in session config. Fix: set attributes centrally. `Secure` only in production with TLS — conditional on environment, with a `SESSION_COOKIE_SECURE`-style toggle to disable it for HTTP testing; never set it for local HTTP dev.

**EXPRESS-SESS-001 (Low).** Insecure: `express-session` with no `name:` (default `connect.sid`); multiple apps on one domain sharing a cookie name. Detect: session config blocks, check `name:`. Fix: `name: 'sessionId'` or similar generic name.

**EXPRESS-SESS-002 (High).** Insecure: `store: new MemoryStore()` or missing `store` (defaults to MemoryStore); hard-coded `secret: 'keyboard cat'`; `cookie-session` storing access/refresh tokens or PII. Detect: search `express-session`, `MemoryStore`, `secret:`; look at `req.session = ...` assignments for sensitive data. Fix: production store (Redis, DB-backed); secrets from environment/secret manager with safe rotation; `req.session.regenerate(...)` on login with safe privilege re-binding. Cookie-backed session data is serialized into the cookie and visible to the client — keep it small and non-secret.

**EXPRESS-CSRF-001 (High).** Applies only when cookies authenticate; `Authorization: Bearer` header auth has no classic CSRF risk. Insecure: cookie-authenticated state-changing endpoints with no CSRF protection; GET for state-changing actions; checks against user-controlled fields. Detect: enumerate non-GET/HEAD routes, identify whether cookies gate auth; look for CSRF middleware/token checks; check JSON APIs, not only HTML forms. Fix: CSRF tokens; minimum a required custom HTTP header if form tokens are impractical; Origin/Referer checks and correct SameSite as defense-in-depth.

**EXPRESS-CORS-001 (Medium; High with credentials).** Insecure: `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`; reflecting any `Origin` without allowlist validation; permissive CORS globally when only a subset needs it. Detect: search `cors(`, `Access-Control-Allow-Origin`, `Access-Control-Allow-Credentials`; check whether cookie auth is used on cross-origin endpoints. Fix: strict origin allowlist, credentialed requests only for intended origins, per-route-group config.

**EXPRESS-PROXY-001 (Medium; High for IP-based auth).** Insecure: `app.set('trust proxy', true)` on an internet-exposed app or behind unknown proxies; security decisions on `req.ip`/`req.protocol`/`req.hostname` without correct proxy trust; rate limiting keyed by spoofable `req.ip`. Detect: search `app.set('trust proxy'`; check nginx/LB header-rewriting behavior; find security logic using `req.ip`, `req.ips`, `req.protocol`, `req.hostname`. Fix: hop count, explicit IP/subnet list, or custom function matching the network; proxies must overwrite `X-Forwarded-For`/`-Host`/`-Proto`.

## Body parsing, parameter pollution, XSS, templates

**EXPRESS-BODY-001 (Low).** Insecure: no explicit body limits; global parsers on all routes when only some need bodies; very high `parameterLimit`. Detect: `express.json(` without `limit` (Express default is 100kb); `express.urlencoded(` `limit`/`parameterLimit`/`depth`; upload/webhook endpoints with special needs. Fix: conservative parser defaults, per-route-group overrides, edge limits.

**EXPRESS-INPUT-002 (Medium).** Insecure: `if (req.query.admin)` without type checks (arrays/objects coerce truthy); passing `req.query` into ORM/NoSQL query objects. Detect: security-sensitive comparisons on `req.query.*` without type enforcement; code assuming query params are strings. Fix: enforce string-only for sensitive params, reject arrays/objects; normalize and document query-parsing settings (simple vs extended).

**EXPRESS-XSS-001 (High).** Insecure: `res.send("<div>" + req.query.q + "</div>")`; untrusted HTML through template "safe" flags/filters; untrusted strings in `res.locals` rendered unescaped (Express docs warn `res.locals` should not contain user-controlled input). Detect: `res.send(` with user input; template safe flags traced to data origin; `res.locals` assignments. Fix: autoescaping template engine with validated data; trusted sanitizer with allowlist policy for rich HTML; CSP.

**EXPRESS-TEMPLATE-001 (Critical if template string/path is attacker-controlled).** Insecure: `res.render(req.query.view, data)` without allowlist; rendering a template string containing user input; loading templates from upload directories. Detect: `res.render(` first argument derived from request/DB; template compilation APIs fed by user content. Fix: allowlisted template names, fixed templates directory; user-defined templates (email editors, theme engines, CMS storage) need strict sandboxing and isolation.

## Files, static, uploads

**EXPRESS-FILES-001 (High).** Insecure: `res.sendFile(req.query.path)`, `res.download(req.params.file)` with no root restriction; routes accepting `..`, encoded traversal, or absolute paths. Detect: trace the `path` argument of `res.sendFile(`/`res.download(`; `fs.readFile`/`createReadStream` on request-derived paths. Fix: server-side ID-to-path mapping; `root: <trusted_base_dir>` with `dotfiles: 'deny'`; strict filename validation; authorization before serving user-specific files. `res.download` sets attachment disposition but does not validate the path for you.

**EXPRESS-STATIC-001 (Medium).** Insecure: `app.use(express.static('uploads'))` with arbitrary user uploads; uploaded HTML/SVG served inline from the app origin. Detect: `express.static(` directories vs upload storage locations; `dotfiles` and `index` options. Fix: uploads outside any static web root, served via controlled routes with safe `Content-Type` and `Content-Disposition: attachment`; `express.static(root, { dotfiles: 'deny'|'ignore', index: false })`. Inactive content (png/jpg) may be safe if extensions are allowlisted before serving.

**EXPRESS-UPLOAD-001 (Low–Medium).** Insecure: arbitrary file types served back inline; `file.originalname` used as storage path; missing size/type validation. Detect: multer/busboy/formidable usage and `limits`; where files are written and how served; whether uploads land under `public/` or a static root. Fix: allowlist + content validation (not extension only), safe storage outside executable/static roots, server-generated random filenames, safe serving.

## Injection, command execution, SSRF

**EXPRESS-INJECT-001 (High, SQL).** Insecure: ``db.query(`SELECT * FROM users WHERE id = ${req.query.id}`)``, string-concatenated SQL. Detect: grep `SELECT`/`INSERT`/`UPDATE`/`DELETE` in JS/TS; trace untrusted input into `.query(`/`.execute(`/raw SQL APIs. Fix: parameterized queries or ORM APIs; validate types (integer IDs) first.

**EXPRESS-INJECT-002 (High, NoSQL).** Insecure: `collection.find(req.body)`; merging `req.query`/`req.body` into Mongo queries (`{ ...req.query }`, `Object.assign(query, req.body)`) allowing `$ne`/`$gt`/`$where` operator injection. Detect: `find(`/`findOne(`/`aggregate(` with request-derived arguments. Fix: schema validation at the boundary; construct query objects from validated fields only.

**EXPRESS-CMD-001 (Critical–High; prove user/attacker control).** Insecure: `exec(req.query.cmd)`, ``exec(`convert ${userPath} ...`)``, `spawn('sh', ['-c', userString])`, `spawn(userString, ['foo'])`, `shell: true` with attacker data. Detect: search `child_process`, `exec(`, `execSync(`, `spawn(`, `fork(`; trace request/DB data into command construction. Fix: prefer a JS implementation or library; otherwise hard-coded/allowlisted executable, `spawn()` argument array, user values after `--` where supported to prevent flag injection.

**EXPRESS-SSRF-001 (Medium; High in cloud/LAN).** Mostly applicable when deployed in cloud/LAN or with other HTTP services on the same box; webhooks may unavoidably need outbound calls. Insecure: `fetch(req.query.url)`; URL-preview/import-from-URL endpoints accepting arbitrary URLs. Detect: `fetch(`/`axios(`/`got(`/`request(`/`node-fetch` with user/DB-derived URLs; webhook testers, previewers, image fetchers. Fix: scheme allowlist (`http`/`https` only — never `file:`/`javascript:`), host allowlist, block localhost/private/link-local/cloud metadata, DNS/IP resolution checks, timeouts, redirect policy, network egress controls.

## Errors, auth abuse, dependencies, DoS, Node runtime

**EXPRESS-ERROR-001 (Low).** Insecure: returning `err.stack` to clients; dev-only error middleware in production; `NODE_ENV` left as development. Detect: final error-handling middleware present? Search `res.status(500).send(err)`; check production env/startup scripts. Fix: production-safe handler returning generic messages, details logged server-side with redaction; never log or return secrets, env vars, sessions, or cookies.

**EXPRESS-AUTH-001 (Medium).** Highly application-specific: inform the user, and only implement with them / walk through options if they ask. Insecure: unlimited login attempts. Detect: auth endpoints vs rate limiting/throttling; search `rate-limiter-flexible`, `express-rate-limit`, gateway policies. Fix: rate-limit consecutive failures per username+IP and failures per IP over a window, at app or edge.

**EXPRESS-DEPS-001 (Medium/Low).** `npm audit` returns many insignificant findings — focus on Express and extremely critical packages, ignore dev tools/bundlers. Do not upgrade packages without the user's consent (may break code); inform them of outdated packages instead. Insecure: EOL Express versions; ignored audit findings without triage; unpinned ranges auto-upgrading. Detect: `package.json`/lockfiles for `express` and critical middleware versions; CI `npm audit`/SCA steps. Fix: latest stable Express and patches, lockfiles, automated scanning and upgrade process.

**EXPRESS-DOS-001 (Low).** Deployment-dependent: recommend a reverse proxy, do not configure one unasked. Insecure: public Node server with no proxy and defaults everywhere; missing server/socket error handlers; extremely permissive timeouts and unlimited body sizes. Detect: `http.createServer`/`https.createServer` timeouts; proxy/gateway timeout and max-body config. Fix: explain proxy/timeout configuration, request size limits, robust error handling so malformed connections do not crash the process.

**EXPRESS-NODE-INSPECT-001 (Critical).** Confirm the detection is in the production path, not local debugging. Insecure: `node --inspect=0.0.0.0:9229 app.js` in production; container/PM2/systemd configs enabling the inspector. Detect: search `--inspect` in Dockerfiles, Procfiles, systemd units, PM2 configs, npm scripts; check `NODE_OPTIONS`. Fix: remove inspector flags from production starts; local dev only, firewalled/loopback.

**EXPRESS-NODE-HTTP-001 (High).** Confirm production path, not local dev. Insecure: HTTP server created with `{ insecureHTTPParser: true }`. Detect: search `insecureHTTPParser` in server creation. Fix: remove it; spec-compliant parsing, normalize ambiguous requests at the edge against request smuggling.

## Scanning heuristics (high-signal patterns)

- TLS/transport: `app.listen(80` with no reverse proxy mention; missing `helmet`; cookies missing `secure` — web-facing apps only, internal apps likely have no TLS.
- Proxy trust: `app.set('trust proxy', true)`; logic on `req.ip`/`req.protocol`/`req.hostname`.
- Headers/fingerprinting: missing `helmet(`; missing `app.disable('x-powered-by')`.
- Cookies/sessions: `express-session` missing `store` (MemoryStore), hard-coded `secret:`, missing `cookie: { secure/httpOnly/sameSite }`; `cookie-session` storing large objects or secrets.
- Body limits: `express.json()`/`express.urlencoded()` without `limit`/`parameterLimit`/`depth`.
- CSRF: POST/PUT/PATCH/DELETE with cookie auth and no tokens/origin checks.
- Open redirects: `res.redirect(req.query.next)` and similar.
- XSS: `res.send(` building HTML from user input; template safe flags; untrusted `res.locals`.
- Files: `res.sendFile(`/`res.download(` paths from requests; `express.static('uploads')`.
- Injection: SQL strings + template literals into DB calls; `child_process.exec`/`execSync`/`shell: true`.
- SSRF: outbound `fetch`/`axios`/`got` to user-provided URLs.
- Brute force: auth endpoints without throttling; no rate-limiting middleware.
- Supply chain: outdated Express; no lockfiles; no `npm audit` workflow.
- Node runtime: `--inspect` in production scripts; `insecureHTTPParser`.
