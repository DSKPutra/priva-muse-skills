# Express (Node.js) Web Security Spec (Express 5.x / 4.19.2+, Node.js LTS)

Normative security spec (MUST/SHOULD/MAY) for secure-by-default generation of Express apps/routes and for security review of existing Express code. Per-rule insecure patterns, detection hints, and scanning heuristics are in the audit-detection detail file; primary sources are in the sources detail file (see Detail Files).

## Safety boundaries (MUST FOLLOW)

- MUST NOT request, output, log, or commit secrets (API keys, passwords, private keys, session secrets, cookies, tokens).
- MUST NOT "fix" security by disabling protections: weakening cookie flags, disabling CSRF defenses for cookie-authenticated apps, permissive CORS, trusting proxy headers from the open internet, debugging/stack traces in production, or disabling TLS without a replacement.
- Findings MUST be evidence-based: file paths, code snippets, middleware/config values, runtime assumptions.
- Treat uncertainty honestly: a protection that might exist in infrastructure (reverse proxy, gateway, WAF, CDN) is reported as "not visible in app code; verify at runtime/config."
- Prefer vetted libraries and platform controls over rolling your own crypto/auth/session/CSRF. Express does not validate or handle user input automatically; that is the application's responsibility.

## Operating modes

**Generation (default).** Follow every MUST; follow every SHOULD unless the user explicitly says otherwise. Prefer safe-by-default APIs and proven libraries. Do not introduce new risky sinks: shell execution, dynamic code evaluation, unsafe redirects, serving user files as HTML, template rendering from untrusted strings, unsafe filesystem paths, SSRF URL-fetch endpoints.

**Passive review (always on while editing).** Notice violations of this spec in touched/nearby code even when no scan was requested; mention them with a brief explanation and safe fix.

**Active audit (explicit scan/audit/vuln-hunt request).** Search systematically and report in the finding format below. Recommended order: (1) entrypoints, deployment manifests, Dockerfiles, process-manager and CI/CD config; (2) Express settings and middleware order (helmet, parsers, auth, sessions, CSRF, CORS); (3) `trust proxy` and IP/protocol/host handling; (4) auth flows, sessions, cookies, password-reset links, redirects; (5) state-changing routes and CSRF; (6) template rendering, XSS, CSP, `res.locals`; (7) uploads, downloads, static files, path traversal; (8) SQL/NoSQL/command injection and unsafe deserialization; (9) outbound requests (SSRF) and webhook delivery; (10) rate limiting and brute-force defenses; (11) dependency hygiene, lockfiles, `npm audit`, Express version.

## Definitions

**Untrusted input** (attacker-controlled unless proven otherwise): `req.params`; `req.query` (values can be strings, arrays, or objects depending on parsing); `req.body` from `express.json()`/`urlencoded()`/`text()`/`raw()`; `req.headers`/`req.get(...)`; `req.cookies`/`req.signedCookies`; upload metadata and filenames (multer `file.originalname`, `file.mimetype`); data from external systems (webhooks, third-party APIs, queues); persisted user content from the DB. With `trust proxy` enabled, `req.ip`, `req.hostname`, and `req.protocol` derive from `X-Forwarded-*` headers and are attacker-controlled if the proxy chain does not overwrite them.

**State-changing request:** creates/updates/deletes data, changes auth/session state, triggers side effects (purchase, email, webhook), or initiates privileged actions.

**Audit finding format:** Rule ID; Severity (Critical/High/Medium/Low); Location (file + function/route/middleware + lines); Evidence (exact snippet); Impact (what goes wrong, who can exploit it); Fix (prefer minimal diff); Mitigation (defense-in-depth if immediate fix is hard); False-positive notes (what to verify if uncertain).

## Production baseline (minimum)

- `helmet()` configured (CSP where applicable); `x-powered-by` disabled.
- Custom 404 and error handlers; no internal stack traces to clients in production.
- Deliberate cookies/sessions: non-default session cookie name; `Secure`/`HttpOnly`/`SameSite` as appropriate; no secrets in cookie-backed sessions (client-readable); no MemoryStore in production.
- Explicit body-parsing limits (`express.json({ limit })`, `express.urlencoded({ limit, parameterLimit, depth })`).
- `trust proxy` explicitly matching the proxy topology, never blindly `true`.
- Brute-force protection and rate limiting on login/auth endpoints.
- Dependencies audited and updated (`npm audit` plus advisory response).

## Rules

### Input, redirects, headers

**EXPRESS-INPUT-001 — Validate all untrusted input (High).** MUST validate, normalize, and type/structure-check untrusted input before security-sensitive logic or dangerous sinks (DB queries, redirects, filesystem, HTML output, shell commands). SHOULD use allowlists over blocklists. MUST reject or safely handle unexpected types/shapes in `req.query`/`req.params`/`req.body`. Use schema validation (zod/joi/express-validator) at route boundaries; normalize types (force IDs to integers, reject arrays where a scalar is expected). Never pass request objects directly into query builders, redirects, paths, or templates.

**EXPRESS-INPUT-002 — HTTP parameter pollution / type confusion (Medium).** `req.query` values may be multi-valued (array/object). MUST treat them as such; SHOULD reject ambiguous multi-valued parameters for security-sensitive fields (`role`, `isAdmin`, `redirect`, `amount`, `userId`) and enforce string-only where a scalar is expected. Document query-parsing settings (simple vs extended).

**EXPRESS-REDIRECT-001 — Open redirects (Medium).** MUST validate redirect targets from untrusted input (`next`, `return_to`, `url`); SHOULD allowlist same-site relative paths only, or a strict domain allowlist; MUST fall back to a safe default. Relative paths must start with `/` and reject `//`, backslashes, and encoded variants; cross-domain redirects require exact-host allowlist and `https`. Keep Express updated (CVE-2024-29041 affected some versions).

**EXPRESS-HEADERS-001 — Security headers via Helmet (Medium).** SHOULD use `helmet()` early in middleware (or equivalent, possibly at the edge — verify). SHOULD configure CSP realistically, avoiding `unsafe-inline` where possible, on pages rendering user-influenced content; CSP `script-src` is the directive that matters most, others can generally be omitted for ease of development. SHOULD set `X-Content-Type-Options: nosniff`, clickjacking defense (`X-Frame-Options` or CSP `frame-ancestors`), and an appropriate referrer policy.

**EXPRESS-FINGERPRINT-001 — Fingerprinting (Low).** SHOULD `app.disable('x-powered-by')` and provide custom 404 and error handlers instead of identifiable default responses.

**EXPRESS-BODY-001 — Body size/parsing limits (Low).** SHOULD set explicit limits: `express.json({ limit })` (Express default 100kb), `express.urlencoded({ limit, parameterLimit, depth })`. Only enable needed parsers; do not parse large bodies on all routes — override per route group; enforce additional limits at the reverse proxy/gateway.

### Cookies, sessions, CSRF, CORS, proxy

**EXPRESS-COOKIE-001 — Cookie attributes (Medium).** Auth/session cookies MUST have: `Secure` in production over TLS only — set conditionally on environment (with a `SESSION_COOKIE_SECURE`-style toggle for HTTP testing), never for local HTTP dev; `HttpOnly`; deliberate `SameSite` (`Lax` baseline, `Strict` if compatible, `None` only with `Secure` and a justified cross-site need). SHOULD avoid broad `domain` (all subdomains) unless required, and set bounded expiry.

**EXPRESS-SESS-001 — Session cookie name (Low).** SHOULD override the default `connect.sid` with a generic name (e.g. `sessionId`).

**EXPRESS-SESS-002 — Session storage and lifecycle (High).** MUST NOT use MemoryStore in production (including by omitting `store`). MUST keep session secrets outside source control and rotate them safely. SHOULD regenerate the session on login/privilege change against fixation. MUST NOT store secrets (tokens, PII) in cookie-backed sessions — the data is serialized into the cookie, visible to the client, and should stay small. Use a production store (Redis, DB-backed).

**EXPRESS-CSRF-001 — CSRF (High).** Applies only to cookie-authenticated apps: header-token auth (`Authorization: Bearer ...`) has no classic CSRF risk. MUST protect all cookie-authenticated state-changing endpoints (POST/PUT/PATCH/DELETE, including JSON APIs, not only forms); never use GET for state changes. Token-based defense is the baseline; if form tokens are impractical, MUST at minimum require a custom HTTP header. Origin/Referer validation, Fetch Metadata, SameSite, and custom headers are defense-in-depth, not a full replacement unless explicitly designed and justified.

**EXPRESS-CORS-001 — CORS (Medium; High if misconfigured with credentials).** If CORS is not needed, MUST keep it disabled. If needed: MUST allowlist trusted origins (never reflect arbitrary `Origin`); MUST NOT combine broad origins with `Access-Control-Allow-Credentials: true`; SHOULD restrict methods, headers, and exposed headers; prefer per-route-group config over global permissive middleware.

**EXPRESS-PROXY-001 — `trust proxy` (Medium; High with IP-based auth).** Behind a reverse proxy/LB, MUST configure `app.set('trust proxy', ...)` to match the real chain — hop count, explicit IP/subnet list, or custom function. MUST NOT blindly set `true` unless the proxy behavior and header rewriting are fully controlled; the last trusted proxy MUST overwrite/remove `X-Forwarded-For`, `X-Forwarded-Host`, and `X-Forwarded-Proto`. Do not base security decisions or rate-limit keys on `req.ip`/`req.protocol`/`req.hostname` unless this is correct.

### Output, templates, files

**EXPRESS-XSS-001 — XSS (High).** MUST escape untrusted content in HTML (autoescaping templates; do not bypass with "safe" flags). MUST NOT inject untrusted strings into HTML unescaped. SHOULD set CSP via Helmet where user-controlled content renders. Keep `res.locals` free of user-controlled input. Rich HTML requires a trusted sanitizer with an allowlist policy.

**EXPRESS-TEMPLATE-001 — Untrusted templates (Critical if template string/path is attacker-controlled).** MUST NOT render templates whose contents or path/name come from untrusted input, or load templates from user-controlled filesystem locations (including upload dirs). Use allowlisted template names in a fixed directory. User-defined templates (email editors, theme engines, CMS storage) are high-risk and require sandboxing and isolation.

**EXPRESS-FILES-001 — Path traversal / file serving (High).** MUST NOT pass user-controlled paths to `res.sendFile()`/`res.download()`/filesystem APIs. SHOULD serve user-selected files with a fixed `root` and `dotfiles: 'deny'`, validate the filename component strictly, and prefer a server-side ID-to-path mapping over client-supplied paths. MUST authorize before serving user-specific files. `res.download` sets attachment disposition but does not validate the path.

**EXPRESS-STATIC-001 — Static serving (Medium).** MUST NOT serve user uploads from a public static directory as active content (HTML/JS/SVG) from the app origin unless explicitly intended and sandboxed; inactive images (png/jpg) may be safe if extensions are allowlisted before serving. Configure `express.static` to deny/ignore dotfiles, disable directory index if unneeded, and set cache controls for immutable assets. Store uploads outside the static root; serve via controlled routes with safe `Content-Type` and `Content-Disposition: attachment` where appropriate.

**EXPRESS-UPLOAD-001 — Uploads (Low–Medium).** SHOULD enforce size limits at app and edge. MUST validate type by allowlist plus content checks, not filename extension alone. MUST store outside executable/static roots where possible, with server-generated random filenames (never trust `originalname` as the storage path). MUST serve potentially active formats as downloads unless explicitly intended.

### Injection and outbound requests

**EXPRESS-INJECT-001 — SQL injection (High).** MUST use parameterized queries or an ORM/query builder that parameterizes. MUST NOT build SQL by string concatenation or template literals with untrusted input. Validate types (e.g. integer IDs) before querying.

**EXPRESS-INJECT-002 — NoSQL/operator injection (High, app-dependent).** MUST validate types/schemas for any query object built from untrusted input and prevent operator injection (`$ne`, `$gt`, `$where`). Never merge `req.query`/`req.body` into query objects; construct queries from validated fields only.

**EXPRESS-CMD-001 — Command injection (Critical–High; prove attacker control).** MUST avoid shell commands with untrusted input; prefer a JS implementation or library. If a subprocess is necessary: MUST NOT use `exec()`/`execSync()` or `shell: true` with attacker-influenced data; SHOULD use `spawn()` with an argument array, a hard-coded or allowlisted executable (never a user-supplied command name), strict parameter allowlists, and user values after `--` where the subcommand supports it (flag-injection defense).

**EXPRESS-SSRF-001 — SSRF (Medium; High in cloud/LAN).** Mainly applicable to cloud/LAN deployments or hosts with other reachable HTTP services; webhooks may unavoidably require outbound calls. MUST treat fetches of user-provided URLs as high risk in those settings. SHOULD allowlist destination hosts/domains, block localhost/private/link-local ranges and cloud metadata endpoints, and perform DNS/IP resolution checks. MUST allow only `http`/`https` schemes (never `file:`/`javascript:`). SHOULD set timeouts, restrict redirects, and consider infrastructure egress controls.

### Errors, abuse, dependencies, runtime

**EXPRESS-ERROR-001 — Error handling (Low).** SHOULD define a centralized error handler last in middleware. MUST NOT return stack traces, internal messages, secrets, env vars, sessions, or cookies to clients in production, or log them; log server-side with redaction and return generic messages. Ensure production settings (`NODE_ENV`) so defaults do not leak detail.

**EXPRESS-AUTH-001 — Brute force (Medium).** SHOULD protect login/auth endpoints, rate-limiting consecutive failures per username+IP and failures per IP over a window (app or edge; e.g. `rate-limiter-flexible`, `express-rate-limit`). Highly application-specific: inform the user, and implement only if they ask, walking through options.

**EXPRESS-DEPS-001 — Dependency hygiene (Medium/Low).** MUST keep Express on a maintained version line; SHOULD pin via lockfiles and review major updates; MAY run `npm audit` in CI/maintenance. Audit output is mostly insignificant noise — focus on Express and extremely critical packages, ignore dev-tool/bundler findings. Do not upgrade packages without the user's consent (breakage risk); inform them of outdated packages instead.

**EXPRESS-DOS-001 — DoS protections (Low).** SHOULD use a reverse proxy for caching, load balancing, and filtering where feasible; MAY configure server/proxy timeouts and connection limits (Slowloris). MUST handle server/socket errors so malformed connections do not crash the process. Deployment-dependent: recommend a proxy, do not configure one unless the user initiates it.

**EXPRESS-NODE-INSPECT-001 — Node inspector (Critical).** MUST NOT run Node with `--inspect` in production (especially bound to non-loopback), via start scripts or `NODE_OPTIONS`; local, firewalled debugging only. Confirm a detection is in the production path, not local dev.

**EXPRESS-NODE-HTTP-001 — Insecure HTTP parsing (High).** MUST NOT use `insecureHTTPParser: true` in production; rely on spec-compliant parsing and normalize ambiguous requests at the edge against request smuggling. Confirm a detection is in the production path, not local dev.

## Detail Files

- `references/javascript-express-audit-detection.md` — per-rule insecure patterns, detection/grep hints, expanded fixes, and practical scanning heuristics. Open during an active audit, or when a rule above needs its detection detail.
- `references/javascript-express-sources.md` — primary sources (Express, Node.js, npm, OWASP; accessed 2026-01-27) mapped to the rules they support. Open to verify a rule or refresh this spec.
