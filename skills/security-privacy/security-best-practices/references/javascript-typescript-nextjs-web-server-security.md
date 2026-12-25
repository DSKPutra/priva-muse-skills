# Next.js (TypeScript/JavaScript) Web Security Spec (Next.js 16.1.x, Node.js 20.9+)

Security spec for (1) secure-by-default generation of Next.js backend code (Route Handlers, API Routes, Server Actions, Proxy/Middleware) and (2) security review/vulnerability hunting, passive (notice while working) and active (scan and report). Normative MUST/SHOULD/MAY; each rule gives required practice, what to flag, and the fix.

## Boundaries (MUST FOLLOW)

- MUST NOT request, output, log, or commit secrets (API keys, passwords, private keys, session cookies, OAuth tokens, `process.env` dumps, DB URLs with credentials).
- MUST NOT "fix" security by disabling protections: origin checks, CORS `*`, skipped authz, cookie flags off, CSP off because it is "hard".
- Findings MUST be evidence-based (paths, snippets, config values). If a protection might exist in infrastructure (proxy/CDN/WAF/platform headers), report "not visible in app code; verify at runtime/config".
- Assume request-facing server code is attacker-reachable absent a clearly enforced auth boundary; "the UI doesn't link to it" is not one.
- TypeScript types are not security boundaries; runtime validation is required (NEXT-INPUT-001).

## Modes and definitions

- **Generation (default):** follow every MUST, and SHOULD unless the user says otherwise. Prefer safe-by-default APIs/proven libraries over custom security code; avoid new risky sinks (dynamic execution, unsafe redirects, serving user files as HTML, SSRF fetchers, SQL strings).
- **Passive review (always on):** notice violations in touched/nearby code while editing; mention briefly with a safe fix, even without a scan request.
- **Active audit (explicit scan):** search systematically for rule violations; audit order, finding format, untrusted-input enumeration, and grep heuristics are in the audit playbook (Detail Files). Confirm data origin, sink type, and controls present before reporting.
- **Untrusted input:** Route Handler `context.params`, search params, `request.headers`/`cookies`, `request.json()`/`formData()`/`text()`; `headers()`/`cookies()`; Pages Router `req.query`/`cookies`/`body`; webhooks/third-party APIs/queues; persisted user content. Attacker-controlled unless proven otherwise.
- **State-changing:** creates/updates/deletes data, changes auth/session state, triggers side effects (purchase, email, webhook), or privileged actions. Server Actions are network-invoked state-changing endpoints.

## Production baseline (MUST in production)

`next build` + `next start` (or platform equivalent) with `NODE_ENV=production`, never `next dev` (NEXT-DEPLOY-001). Self-hosted public deployments: reverse proxy/edge (e.g. nginx) in front for malformed requests, slow attacks, payload limits, rate limiting. Baseline security headers globally (NEXT-HEADERS-001/CSP-001); secure session cookies (NEXT-SESS-001); server-only code/secrets out of client bundles — `NEXT_PUBLIC_*` is public, inlined at build time (NEXT-SECRETS-001/002).

## Rules

**NEXT-DEPLOY-001 No `next dev` in production (High if production).** MUST use production builds/runtime for public deployments, `NODE_ENV=production` (Next.js defaults it from the command — verify the runtime; dev mode's error/reporting behavior is not designed for production exposure). Hosted Next.js platforms handle this; dev locally is fine — flag only production entrypoints: `next dev` in Docker `CMD`/Procfile/start command, `NODE_ENV=development` in prod config, public debug endpoints. Check `package.json`, manifests, Kubernetes/PM2/systemd. Fix: build in CI, `next start` at runtime.

**NEXT-SUPPLY-001 Supported, patched releases (High; Critical if known-vulnerable).** MUST run a supported line, apply security updates promptly, treat advisories as urgent. Flag EOL versions without backported fixes, ignored advisories, vulnerable pins; check `package.json`/lockfiles vs support policy/advisories. React2Shell (CVE-2025-66478, https://nextjs.org/blog/CVE-2025-66478): older than 15.0.5, 15.1.9, 15.2.6, 15.3.6, 15.4.8, 15.5.7, or 16.0.7 per line is vulnerable. Fix: upgrade; add update process + CI checks.

**NEXT-SECRETS-001 Secrets never committed/browser-exposed (High; Critical if client-exposed).** Secrets in env vars/secret manager; MUST NOT commit `.env*`; any `NEXT_PUBLIC_*` is public. Flag committed `.env*`, `NEXT_PUBLIC_API_KEY`/`_SECRET`/`_DATABASE_URL`, `process.env` rendered to HTML or returned from APIs. Scan git history and repo files for `.env` content and `DB_PASS=`/`API_KEY=`/`SECRET=` patterns, `NEXT_PUBLIC_` names, `process.env` in client/shared modules. Fix: server-only vars, ignore `.env*`, inject at deploy, rotate leaked keys.

**NEXT-SECRETS-002 Server/client boundary is a security boundary (High).** MUST NOT import server-only modules (DB clients, admin SDKs, secret code) into Client Components/client-bundled paths; SHOULD use a DAL/server-only modules. Flag such imports in `"use client"`, shared `lib/` referencing secrets, `pg`/`mysql2`/`mongoose`/`prisma` in client paths, `process.env` in UI. Fix: `lib/server/*` imported only from handlers/Server Components/Actions; server-only guard/tests.

**NEXT-AUTH-001 Server-side authn/authz everywhere (High).** MUST enforce auth server-side in Route Handlers (`app/**/route.ts`), API Routes (`pages/api/**`), and Server Actions; client checks (hidden UI, client guards) never suffice. Flag handlers without session verification, mutating actions without identity/permission checks, authz only in components, admin actions triggered by query params/form submits. Enumerate handlers, grep `"use server"`. Fix: central auth helpers in every protected endpoint; least-privilege role/ownership checks per action.

**NEXT-AUTH-002 Proxy/Middleware coverage gaps (High).** If Proxy/Middleware does auth, it should run on all routes and its `matcher` MUST cover every protected route; gaps are auth bypass. Proxy is optimistic checks, not complete authz. Flag matchers missing `/api/*` or route groups, denylists missing internal/RSC variants; compare matcher to full route set incl. `app/api/**`, `pages/api/**`; static/internal exclusions must be intentional. Fix: allowlist protected prefixes or global Proxy with internal allow/deny; test unauthenticated denial.

**NEXT-CSRF-001 CSRF on cookie-authenticated mutations (High).** MUST protect state-changing POST/PUT/PATCH/DELETE relying on cookie auth (no CSRF risk with header/token auth). Server Actions: Next.js Origin/Host comparison mitigates CSRF — never weaken; extra trusted origins (e.g. a trusted proxy domain) only via strict `allowedOrigins` allowlist. Route Handlers/API Routes need explicit tokens and/or strict Origin/Referer + SameSite + custom headers. Flag cross-site mutations without token/origin checks, `allowedOrigins: ['*']`/wildcards/reflect-Origin, GET that mutates. Fix: token strategy; `SameSite=Lax`/`Strict` (not sufficient alone); strict Origin for JSON APIs. XSS defeats CSRF defenses.

**NEXT-SESS-001 Secure session cookies in production (Medium).** Prod/HTTPS auth cookies MUST set `Secure`, `HttpOnly`, `SameSite: 'Lax'` (or `'Strict'`). `SameSite: 'none'` only if cross-site truly needed, then `Secure` mandatory. Set `Secure` only in production — it breaks local HTTP dev; condition on production mode with an override like `SESSION_COOKIE_SECURE` for HTTP testing. Flag `secure: false` in prod, `httpOnly: false` auth cookies, needless `none`; check `cookies().set`, `Set-Cookie`, auth-library config. Fix at auth layer; avoid wide cookie `domain` unless subdomain-wide is required.

**NEXT-SESS-002 Bounded, rotation-resistant sessions (Low).** SHOULD bound lifetimes, rotate session IDs on login/privilege change. MUST NOT store sensitive secrets in client-readable storage incl. unencrypted cookies. Flag long-lived admin sessions, "remember me forever" privileged roles, tokens in non-HttpOnly cookies/`localStorage`. Fix: short privileged lifetimes, refresh rotation, opaque IDs with secrets server-side.

**NEXT-INPUT-001 Runtime validation mandatory (High).** MUST validate/normalize all attacker input at runtime (schemas, types, bounds); `req.body` is `any`, Server Action arguments are hostile. Flag trusted body shapes, `params`/`searchParams` straight into DB/paths, assumed JSON types; grep `req.body.` and `await request.json()` and verify validation exists. Fix: schema validation (zod/yup/valibot), 4xx on invalid, strict UUID/int IDs with length/charset limits.

**NEXT-HEADERS-001 Essential security headers (Low).** SHOULD set CSP, `X-Content-Type-Options: nosniff`, clickjacking defense (CSP `frame-ancestors` and/or `X-Frame-Options`), `Referrer-Policy`/`Permissions-Policy` as appropriate — app or edge. Flag none anywhere, unintended iframing, sniffing exposure; check Proxy/Middleware `response.headers.set(...)`, else "verify at edge/CDN". Fix centrally via Proxy/headers, consistently across routes.

**NEXT-CSP-001 CSP with script nonces (Medium).** SHOULD deploy CSP with script nonces per Next.js guidance; `script-src` matters most, other directives lower priority/may omit for dev ease. MUST NOT loosen (e.g. `script-src 'unsafe-inline'`) without explicit risk acceptance. Flag missing CSP with user HTML/markdown, broad inline/eval, `next/script` without required nonce. Fix: consistent nonce CSP, fewer inline scripts, no `eval`. Defense-in-depth only.

**NEXT-XSS-001 Reflected/stored XSS (High).** Rely on React escaping; MUST NOT insert untrusted HTML without sanitization. Sinks: `dangerouslySetInnerHTML`, user strings in `<script>`/event attributes, uploaded HTML served active. Flag unsanitized `__html`, raw-HTML markdown without sanitizer, user content as `text/html`, HTML string concatenation, preview features. Fix: maintained sanitizer, strict allowlists; prefer text; CSP reduces impact.

**NEXT-ACTION-001 Server Actions are public endpoints (High; Critical if privileged).** Same controls as handlers: authn/authz, validation, CSRF/origin, rate limiting sensitive actions. Never assume unreachable/internal. Flag `"use server"` DB writes without auth, broad `allowedOrigins` to "make it work"; inventory all exported actions. Fix: fail-closed authz wrapper; minimal audited `allowedOrigins`.

**NEXT-ACTION-002 No secrets via action closure/binding (Medium; High if important).** Treat closed-over values as sensitive and design intentionally: they are encrypted/signed, but `.bind` values are not — never bind secrets. A stable Server Action encryption key is itself a secret: store securely, never commit/log. Flag `action.bind(null, process.env.SECRET)`, bound tokens/client-influenced IDs, logging secret arguments. Fix: fetch secrets inside the action; minimal validated arguments.

**NEXT-CACHE-001 No leaks via static/shared caching (High; Critical if cross-user).** User-specific/sensitive responses MUST NOT be static or shared-cached. GET handlers opt into caching only for public data; treat `use cache` as cross-user unless proven private; no per-user DB results in shared cache without per-user key. SHOULD set `Cache-Control: no-store`/`private` on sensitive responses. Flag `dynamic = 'force-static'` on user data, `use cache`/`cacheLife`/`unstable_cache`/`revalidate` around user data, cached auth GETs, removing `cookies()`/`headers()` making a route static. Fix: dynamic + `no-store`; user-keyed private cache only if needed.

**NEXT-FILES-001 Safe uploads (Medium).** MUST limit size at edge and app; validate type by allowlist + content checks, not extension; store outside `public/` (static-served); serve active formats as `Content-Disposition: attachment` unless intended. Flag arbitrary types inline, user filename as path, `public/uploads/` writes, downloads serving user files inline/`text/html`; search `formData()`/multipart, `fs.writeFile`, storage SDKs. Fix: object store (S3/GCS) or safe dir outside static roots; random filenames, separate metadata.

**NEXT-PATH-001 Path traversal (High).** MUST NOT use user strings as filesystem paths; validate/normalize, allowlists, safe base directories. Flag `fs.readFile(searchParams.get('path'))`, `path.join(base, userPath)` without normalization/boundary check; search `fs.` in handlers, `path.join`/`resolve` from params. Fix: opaque IDs → server paths; resolved path must stay in base; disallow `..` in created URLs.

**NEXT-SSRF-001 User-influenced outbound URLs (Medium; High internal).** Server `fetch()` to user URLs is high-risk, mainly cloud/LAN/same-box services; webhooks may unavoidably need it. SHOULD allowlist hosts; block localhost/private/link-local/metadata; `http:`/`https:` only; strict timeouts, restricted redirects. Flag `fetch(req.query.url)`, URL-preview/import/webhook-tester fetching arbitrary URLs; trace every server `fetch(` origin. Fix: parse + allowlist, re-resolve DNS/IP blocking private ranges, `AbortSignal` timeout.

**NEXT-REDIRECT-001 Open redirects incl. auth flows (Low).** MUST validate `next`/`redirect`/`returnTo`; prefer same-site relative paths; absolute only allowlisted; `http`/`https` only, never `javascript:`. Flag `redirect(searchParams.get('next'))`, unchecked `NextResponse.redirect`/`res.redirect`. Fix: relative `/path` only, reject `//evil.com`/absolute, safe default fallback.

**NEXT-CORS-001 Explicit least-privilege CORS (Medium; High with credentials).** Disabled if unneeded (API Routes are same-origin by default). If enabled: allowlist origins, never reflect arbitrary Origin, never broad origins + credentials, restrict methods/headers. Flag `Access-Control-Allow-Origin: *` with `Allow-Credentials: true`, Origin reflection, permissive `OPTIONS`. Fix: strict allowlist, minimal methods/headers; cross-origin cookies only if necessary and reviewed.

**NEXT-WEBHOOK-001 Verify webhooks on raw body (Medium).** MUST verify signatures over the raw request body, not re-serialized JSON. Flag verification over `JSON.stringify(req.body)`, webhooks with no signature/allowlist; check `/api/webhook`-style endpoints for raw-body verification. Fix: disable body parsing only on webhook routes, read raw bytes safely, verify, then parse.

**NEXT-INJECT-001 SQL injection (High).** Parameterized queries/ORM only; MUST NOT concatenate/template SQL with untrusted input. Flag `` db.query(`... ${id}`) ``, `"WHERE name = '" + user + "'"`; grep `SELECT`/`INSERT`/`UPDATE`/`DELETE`, trace input into DB calls. Fix: prepared statements/ORM APIs; validate/coerce types.

**NEXT-INJECT-002 OS command injection (Critical–High).** MUST avoid OS commands with attacker input; if necessary, args array not shell string, no `shell: true` with influenced strings, strict allowlists. Flag `exec("convert " + filename)`, `spawn("bash", ["-c", input])`, `spawn(input, ...)`; search `child_process`/`exec`/`spawn`/`shell: true`. Fix: library APIs; hard-coded commands, allowlisted params, `--` flag separator.

**NEXT-INJECT-003 Dynamic execution/unsafe deserialization (High–Critical).** MUST NOT `eval`/`new Function`/`vm.runIn*` untrusted strings; YAML/XML/custom deserialization needs safe parsers + strict schemas. Flag `eval(req.body.code)`, non-literal `require(`, unsafe `js-yaml`/XML parsing of input. Fix: remove dynamic execution; safe interpreters/strict parsers; constrain input.

**NEXT-LOG-001 Logging must not leak secrets (Medium).** MUST NOT log `Authorization`, cookies/session tokens, credential bodies, env/config dumps; SHOULD structured logging with redaction. Flag `console.log(req.headers)` in auth endpoints, `console.log(process.env)`; search `console.log(`/`logger.info(`/`debug(` in routes/actions. Fix: redact, log minimally.

**NEXT-ERROR-001 No implementation details in errors (Low).** MUST NOT expose stack traces/internal details in production. Flag `err.stack` in JSON, `res.status(500).json(err)`, `Response.json(err)`, detailed exceptions to unauthenticated users. Fix: generic client messages; redacted server-side detail.

**NEXT-PROXY-001 Header smuggling/unsafe forwarding (Medium).** Do not forward attacker-controlled `x-forwarded-*` without a trusted proxy chain; do not forward `Authorization`/cookies to unrelated services. Flag blind header cloning into outbound `fetch()`; search `headers()`/`request.headers` use and Proxy/Middleware header rewrites. Fix: allowlist forwarded headers explicitly.

**NEXT-HOST-001 Host/Origin-derived URLs allowlisted (Medium).** MUST NOT build security-sensitive absolute URLs (password reset, OAuth callback, email verification) from unvalidated `Host`/`x-forwarded-host`. Flag `"https://" + headers.get("host")`, unvalidated forwarded host in auth emails; grep `.get('host')`/`.get('x-forwarded-host')`. Fix: configured canonical origin (e.g. `APP_ORIGIN=https://example.com`), fail closed.

**NEXT-DOS-001 Rate limiting/resource controls (Medium).** SHOULD throttle login, password reset, signup, expensive Server Actions, webhook ingestion; MUST limit request sizes (NEXT-LIMITS-001); self-hosted also relies on reverse proxy. Flag unthrottled auth endpoints, expensive unauthenticated/unlimited actions (send email, charge, generate report). Fix: edge + app user/IP throttles; queues for heavy work, 202 where apt.

**NEXT-LIMITS-001 Request/body size limits (Medium).** MUST enforce size limits at edge and app (uploads: NEXT-FILES-001). Flag `serverActions.bodySizeLimit` raised without justification, `bodyParser: false` outside webhook raw-body verification, unbounded `request.text()`/`formData()` reads. Fix: smallest fitting limits; justify/document increases.

## Detail Files

- `~/workspace/custom-skills/security-best-practices/references/javascript-typescript-nextjs-audit-playbook.md` — active-audit order, finding format, full untrusted-input enumeration, scanning-heuristic grep patterns; open with `muse.read` for an explicit scan/audit.
- `~/workspace/custom-skills/security-best-practices/references/javascript-typescript-nextjs-sources.md` — Next.js docs, advisories, and OWASP references behind these rules (accessed 2026-01-27); open with `muse.read` to verify a rule against current docs.
