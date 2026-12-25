# React Frontend Security — Sources (accessed 2026-01-26)

Companion to `javascript-typescript-react-web-frontend-security.md`. Open to verify a rule's basis or follow a reference.

## Primary React documentation

- React 19 stable announcement — https://react.dev/blog/2024/12/05/react-19
- React DOM docs: `dangerouslySetInnerHTML` warning — https://react.dev/reference/react-dom/components/common#dangerouslysetting-the-inner-html
- React (legacy) JSX escaping statement (React DOM escapes values embedded in JSX before rendering) — https://legacy.reactjs.org/docs/introducing-jsx.html

## OWASP Cheat Sheet Series

- Cross Site Scripting Prevention (framework escape hatches; React `dangerouslySetInnerHTML` without sanitization; React cannot safely handle `javascript:`/`data:` URLs without specialized validation) — https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- Content Security Policy (defense in depth, not the only defense; can enforce SRI even on static sites; delivery via response headers preferred) — https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html
- Cross-Site Request Forgery Prevention (SameSite Lax/Strict/None as defense-in-depth, Lax often the usability/security balance, not a complete substitute) — https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- HTML5 Security (avoid sensitive info/session IDs in local storage, one XSS steals all Web Storage; postMessage origin checks, validate data, avoid eval/innerHTML; tabnabbing, sandboxed frames; `textContent` over `innerHTML`) — https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html
- Third Party JavaScript Management (vendor server compromise can inject malicious JS; arbitrary code execution and disclosure to third parties) — https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Javascript_Management_Cheat_Sheet.html
- File Upload (allowlist extensions, validate type, generate filenames, limit size, store outside webroot, client-side active content when files publicly retrievable) — https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- NPM Security best practices (enforce lockfile, `npm ci` / `yarn install --frozen-lockfile`, install-time script risk, `--ignore-scripts`) — https://cheatsheetseries.owasp.org/cheatsheets/NPM_Security_Cheat_Sheet.html

## Browser / platform references (MDN, W3C)

- Trusted Types API (transform/sanitize input before injection sinks; HTML sinks `innerHTML`/`document.write`, JS URL sink `script.src`) — https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API
- W3C Trusted Types spec (lock down sinks to typed values from reviewed policies) — https://www.w3.org/TR/trusted-types/
- Subresource Integrity (verify fetched CDN resources against a cryptographic hash) — https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity
- Clickjacking defenses overview (`X-Frame-Options`, CSP `frame-ancestors`) — https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/Clickjacking
- Using Service Workers (HTTPS required; proxy-like request/response behavior) — https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers
- Secure contexts (powerful APIs restricted to HTTPS) — https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts
- Link `rel` values (noopener/noreferrer) — https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel

## Build tooling / env exposure

- Create React App env variables warning (do not store secrets; env vars embedded in build, visible to anyone inspecting files) — https://create-react-app.dev/docs/adding-custom-environment-variables/
- Vite env variables security notes (client-exposed variables end up in the client bundle; no sensitive info) — https://vite.dev/guide/env-and-mode

## Auth / token storage

- OAuth 2.0 for Browser-Based Apps (tokens in persistent browser storage like localStorage accessible to malicious JS via XSS) — https://datatracker.ietf.org/doc/html/draft-ietf-oauth-browser-based-apps

## Dependency tooling

- npm audit docs (submits dependency tree to registry for known-vulnerability report; some vulns need manual review) — https://docs.npmjs.com/cli/v10/commands/npm-audit/
- npm ci docs (CI use; requires existing lockfile; fails if `package.json` and lockfile do not match) — https://docs.npmjs.com/cli/v10/commands/npm-ci/

## Sanitizer

- DOMPurify (XSS sanitizer for HTML/SVG/MathML) — https://github.com/cure53/DOMPurify
