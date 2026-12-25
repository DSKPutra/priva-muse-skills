# React (JavaScript/TypeScript) Web Security Spec (React 19.x, TypeScript 5.x)

Security spec for (1) secure-by-default generation and modification of React code and (2) security review / vulnerability hunting in existing React code, passive (notice issues while working) and active (scan the repo and report). Normative requirements (MUST/SHOULD/MAY) plus audit rules: what bad patterns look like and how to fix them.

## Boundaries (MUST FOLLOW)

- MUST NOT request, output, log, or commit secrets (API keys, OAuth client secrets, private keys, session cookies, JWTs, signing keys). Anything shipped to the browser is observable (view-source, devtools, proxies); never treat client code or bundle env vars as secret.
- MUST NOT "fix" security by disabling protections: turning off CSP, adding `unsafe-inline`/`unsafe-eval` without a documented constrained plan, disabling CSRF protection when using cookies, widening CORS, skipping sanitization, or shipping "temporary" bypasses.
- Audit findings MUST be evidence-based: file paths, code snippets, configuration values.
- Treat uncertainty honestly: a protection possibly in infra (CDN/WAF/reverse proxy) is "not visible in app code; verify via runtime headers / edge config".
- Assume any data crossing a trust boundary (URL, storage, network, postMessage, third-party scripts) is attacker-influenced unless proven otherwise.

## Operating modes

- **Generation (default):** follow every MUST; follow every SHOULD unless the user explicitly says otherwise; prefer safe-by-default APIs and proven libraries over custom security code; introduce no new risky sinks (raw HTML insertion, `innerHTML`, dynamic code execution, untrusted redirects, third-party script injection, unsafe token storage).
- **Passive review (always on while editing):** notice violations in touched/nearby code even without a scan request; mention them with a brief explanation and safe fix.
- **Active audit (explicit scan/audit/hunt request):** systematically search for violations of every rule below, in the order in the audit-detection detail file, and report each finding with: Rule ID; Severity (Critical/High/Medium/Low); Location (file + component/function + lines); Evidence (exact snippet); Impact (what could go wrong, who can exploit it); Fix (prefer minimal diff); Mitigation (defense-in-depth if immediate fix is hard); False-positive notes (what to verify if uncertain).

## Definitions

**Untrusted input** (attacker-controlled unless proven otherwise): URL-derived data (`window.location`, query, hash, route params); browser storage (`localStorage`, `sessionStorage`, `IndexedDB`, including app-written data — XSS or extensions can tamper); `postMessage` payloads; remote API / proxied webhook / GraphQL / CMS / feature-flag data; persisted user content (profiles, comments, rich text, markdown); third-party script or tag-manager output unless strongly controlled.

**State-changing request:** creates/updates/deletes data, changes auth/session state, triggers side effects (purchase, email, webhook), or initiates privileged actions — usually `fetch`/`axios` calls or form submissions. With cookie auth these are CSRF-relevant (REACT-CSRF-001).

## Production baseline

- Ship a production build (minified, no dev-only overlays/tools, correct mode flags); build-time configuration MUST NOT embed secrets — build-time env vars are public.
- Source maps are sensitive operational artifacts: don't publish them publicly, or publish only behind auth / to an error-reporting provider; they reveal code structure and internal URLs.
- Browser-enforced protections are the baseline expectation for modern apps (SHOULD, with the MUST conditions in the rules): CSP, SRI for CDN third-party assets (or self-host), clickjacking defense (`frame-ancestors` and/or `X-Frame-Options`, unless embedding is an explicit product requirement) — REACT-CSP-001, REACT-SRI-001, REACT-HEADERS-001.
- High-risk features, MUST if used: rendering user HTML/markdown/rich text — sanitize before insertion, no raw DOM sinks (REACT-XSS-001, REACT-MARKUP-001); service workers/PWA — HTTPS and safe caching/update strategy (REACT-SW-001).

## Rules

### REACT-CONFIG-001: Never embed secrets in the client bundle — Critical if secrets exposed
MUST NOT place secrets in React code, `public/` assets, or client build-time env vars (`REACT_APP_*`, `VITE_*`, `NEXT_PUBLIC_*`); assume any runtime-available value is extractable. Bad: hard-coded secrets, committed `.env`, secrets in `public/config.json`. Fix: move secrets server-side (API, BFF, serverless); if the browser must call third-party APIs, have a backend mint short-lived scoped tokens. CRA and Vite both warn client env vars are embedded in the bundle and public.

### REACT-XSS-001: `dangerouslySetInnerHTML` only sanitized — High only if attacker-controlled HTML provably reaches it
Avoid unless absolutely necessary. If used, MUST sanitize with a proven sanitizer (e.g. DOMPurify, for HTML/SVG/MathML) with allowlist-oriented config, keep sanitization centralized and heavily reviewed, add CSP, consider Trusted Types (REACT-TT-001). Bad: `__html` from API/URL/storage; regex/ad-hoc stripping or incomplete allowlists as "sanitization". Fix: render structured data as React elements; if rich text is required, sanitize then render.

### REACT-XSS-002: Rely on React escaping; do not bypass it — High when bypassed
Render untrusted strings via JSX interpolation (`{value}`) and props — React DOM escapes embedded JSX values by default. MUST NOT build HTML strings from untrusted data and inject them (`element.innerHTML = userValue`, `document.write`, `insertAdjacentHTML`). Treat any escape hatch as high-risk, requiring review; if HTML is truly needed, REACT-XSS-001 + REACT-TT-001.

### REACT-DOM-001: Avoid DOM XSS sinks — High
Avoid direct DOM injection sinks even outside React rendering unless strongly controlled: `innerHTML`, `outerHTML`, `document.write`, `insertAdjacentHTML`, `DOMParser.parseFromString(untrusted, 'text/html')` followed by insertion, `createContextualFragment`. If a sink is required, inputs MUST be trusted/validated/sanitized and Trusted Types SHOULD be enforced. Prefer `textContent` for text, React rendering over manual DOM work, a vetted sanitizer for required HTML parsing.

### REACT-URL-001: Validate untrusted URLs in `href`, `src`, navigation, redirects — High only if provably attacker-controlled
Allowlist schemes and, where applicable, hosts: typically only `https:` (maybe `http:` for localhost/dev) and relative URLs; explicitly block `javascript:` and dangerous `data:` without specialized validation and a clear use case — React cannot safely handle those schemes alone. Prefer same-site relative paths (`/settings`). Bad: `<img src={userUrl}>` (tracking/exfil; worse for scripts/iframes), `window.location = next`, `navigate(next)` from query params unvalidated. Fix: shared `safeUrl()` — parse with `new URL(value, base)`, enforce scheme + host allowlist or same-origin, redirects relative-only or strict origin allowlist, safe default on failure.

### REACT-MARKUP-001: Markdown/rich text configured safely — Medium
Assume user/CMS markdown is attacker-controlled; raw HTML MUST NOT render unless sanitized. SHOULD prefer renderers that disallow raw HTML by default, can be configured to, or sanitize output. Bad: raw-HTML passthrough (`rehype-raw`, `allowDangerousHtml`, `sanitize: false`), inline untrusted SVG/MathML/HTML. Fix: disable passthrough; sanitize output (DOMPurify) before rendering.

### REACT-TT-001: Trusted Types to harden DOM XSS sinks — Low
SHOULD enable in report-only mode first, enforce once violations are fixed. Centralize a small number of tightly scoped policies (HTML policy sanitizes; script-URL policy strict-allowlist); treat policies as high-risk code; MUST NOT create pass-through policies returning raw untrusted strings. Scattered policies are hard to audit.

### REACT-CSP-001: CSP as defense-in-depth — Medium to High
SHOULD deploy in production; MUST for apps rendering untrusted content or integrating third-party scripts. Avoid `unsafe-inline`/`unsafe-eval`; use nonces/hashes for needed inline scripts; CSP can also encourage/require SRI. Bad: no CSP on the app shell, broad `unsafe-inline`/`unsafe-eval` without justification, `script-src *`. Fix: CSP via HTTP response headers (preferred), report-only first, then enforce. CSP is defense-in-depth, never the only defense.

### REACT-SRI-001: SRI for third-party scripts/styles, or self-host — Low
Third-party JS is equivalent to arbitrary code in your origin. From a CDN/third party: SHOULD use SRI (`integrity=...`) with `crossorigin` where applicable, pin exact versions (no "latest" URLs), prefer self-hosting critical code. Bad: unpinned CDN script without integrity; tag managers dynamically loading arbitrary scripts without governance (REACT-3P-001).

### REACT-3P-001: Minimize and govern third-party JS and tag managers — High
MUST minimize third-party scripts, treat each as supply-chain risk, and know exactly what executes in your origin and why — a vendor compromise can inject malicious JS, executing arbitrary code and disclosing sensitive info. Governance: review and pin versions or mirror in-house; restrict data access via a controlled data layer; SRI + CSP; sandbox untrusted UI in iframes where possible. Bad: unreviewed analytics/ads with full DOM/cookie/storage/user-data access; tag managers changeable by non-engineering roles with no change control.

### REACT-AUTH-001: Token/session handling resilient to XSS — Medium
SHOULD avoid session identifiers and long-lived tokens in `localStorage`/Web Storage — one XSS can steal everything there. SHOULD prefer HttpOnly cookies for session tokens when possible (requires CSRF strategy, REACT-CSRF-001); if tokens must be client-side, short-lived in-memory with refresh, scoped and rotated, never long-lived bearer/refresh tokens in persistent storage. Never treat Web Storage data as trusted.

### REACT-CSRF-001: CSRF-protect cookie-authenticated state-changing requests — High
Not a concern if auth is via Authorization header rather than cookies. With cookie auth: MUST protect POST/PUT/PATCH/DELETE with a CSRF token mechanism (synchronizer token or double-submit cookie) validated server-side; SameSite cookies and Origin/Referer validation are defense-in-depth, not the sole defense (SameSite Lax is often the usability/security balance). Bad: `fetch('/api/transfer', {method: 'POST', credentials: 'include'})` with no CSRF token/header; GET for state-changing operations.

### REACT-AUTHZ-001: No frontend-only authorization — High only if used as primary protection
Frontend authorization checks are UX only; the server MUST enforce authorization for every protected resource/action. Bad: actions hidden in UI but callable via API unchecked; `if (user.isAdmin)` gating with no server enforcement. In a frontend-only audit, report "client checks are not security; verify backend".

### REACT-NET-001: No exfiltration/credential leakage via dynamic outbound requests — Medium to High
MUST NOT make authenticated requests to attacker-controlled origins; user input SHOULD NOT control request destination (scheme/host/port). SHOULD centralize fetch/axios clients: fixed `baseURL` or strict allowlist, strict redirect handling, explicit `credentials`. Bad: `fetch(userUrl, {credentials: 'include'})`, `axios.create({baseURL: userBase})`, client URL-fetch/preview hitting arbitrary domains with sensitive headers. Strip credentials/Authorization for any non-allowlisted destination.

### REACT-REDIRECT-001: Prevent open redirects and untrusted navigation — Medium
MUST validate `next`/`returnTo`/`redirect` targets from untrusted input (see also REACT-URL-001): SHOULD only allow same-site relative paths (`/^\/[^\s]*$/`) or a strict allowlist of trusted origins; fall back to a safe default (`/`). Bad: `window.location.href = new URLSearchParams(location.search).get('next')`, `navigate(next)` from query params. Open redirects feed phishing and undermine SSO/OAuth flows.

### REACT-SW-001: Service workers are high-privilege — Medium
MUST serve over HTTPS (except `localhost` dev), secure contexts only — service workers act as request/response proxies. MUST NOT cache sensitive authenticated API responses unless explicitly designed and threat-modeled; default to static assets only (JS/CSS/images), user-scoped cache keys if user data must be cached, never long-lived PII/user content shared across accounts. Safe updates: versioned caches, remove old caches on activate, prompt reload.

### REACT-HEADERS-001: Essential security headers on the app shell — Medium
SHOULD set, and MUST ensure set somewhere (app, CDN, or edge) even if not in the repo: CSP, `X-Content-Type-Options: nosniff`, clickjacking protection (`frame-ancestors` and/or `X-Frame-Options`), `Referrer-Policy`, `Permissions-Policy` as appropriate. Absent in repo = "verify at runtime/edge", not automatically a finding. Set centrally at the edge; CSP report-only → enforce.

### REACT-POSTMSG-001: Validate `postMessage` origin; payload is untrusted — Medium to High, by what messages can do
MUST specify exact `targetOrigin` when sending (not `*`) absent a strict reason; MUST validate `event.origin` and message shape/schema (e.g. zod) on receipt; MUST NOT evaluate message data as code or insert it as HTML. Bad: `postMessage(data, '*')` to unknown targets; `eval(e.data)`; `element.innerHTML = e.data`. Treat payload strictly as data, render via React.

### REACT-FILE-001: Uploads/previews must not create active-content vulnerabilities — Medium, High if stored XSS possible
Treat uploaded files and previews as malicious; MUST NOT render uploaded HTML/SVG/other active content inline unless sanitized and explicitly required (including `dangerouslySetInnerHTML` or unsanitized `<iframe srcdoc>`). SHOULD validate file types client-side for UX only; server enforces the real policy: extension allowlist, type validation, generated filenames, size limits, scanning, storage outside webroot. Prefer download/attachment flows for risky types.

### REACT-SUPPLY-001: Dependency and supply-chain hygiene — Low
MUST use a lockfile and reproducible CI installs (`npm ci`, `yarn install --frozen-lockfile`, pnpm equivalent — abort on `package.json`/lockfile mismatch). Audit regularly (`npm audit` / `npm audit fix`, GitHub Dependabot/alerts) and respond quickly to advisories for React, react-dom, routers, build tooling (Vite/Webpack), sanitizers, auth libs; some audit findings need manual review. Bad: no/ignored lockfile, `npm install` in CI, unpinned or unreviewed high-risk deps, sudden major updates without review, blindly running install scripts. Reduce install-script and typosquatting exposure (consider `--ignore-scripts` where feasible).

## Detail Files

- `~/workspace/custom-skills/security-best-practices/references/javascript-typescript-react-audit-detection.md` — audit order, high-signal grep/scanning heuristics, and per-rule detection hints; open for an active audit/scan or to detect a specific rule, with `muse.read`.
- `~/workspace/custom-skills/security-best-practices/references/javascript-typescript-react-sources.md` — sources accessed 2026-01-26 (React, OWASP Cheat Sheets, MDN/W3C, CRA/Vite, OAuth browser-apps draft, npm, DOMPurify) with what each supports; open to verify a rule's basis, with `muse.read`.
