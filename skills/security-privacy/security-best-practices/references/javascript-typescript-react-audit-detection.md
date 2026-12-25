# React Audit Detection — order, grep heuristics, per-rule detection

Companion to `javascript-typescript-react-web-frontend-security.md`. Open for an active audit/scan, or to check how to detect a specific rule. Rule requirements, severities and fixes live in the main document.

## Audit order

1. App entrypoints, build tooling (Vite/Webpack/CRA/Next), deployment configs, CDN/static hosting config.
2. Secrets & configuration exposure (env vars, runtime config injection, source maps).
3. Rendering of untrusted data (XSS/DOM XSS), especially `dangerouslySetInnerHTML`, markdown/HTML renderers, URL attributes.
4. Direct DOM usage and dangerous JS execution (`innerHTML`, `eval`, `new Function`, `document.write`, etc.).
5. Auth & session patterns (token storage, cookies, CSRF interactions, OAuth flows).
6. Network layer (axios/fetch wrappers, dynamic base URLs, credentialed requests, data exfil risks).
7. Navigation & redirect handling (open redirects, `window.location`, `target=_blank`, `window.open`).
8. Third-party scripts/tags/analytics and integrity controls (CSP, SRI).
9. Service worker/PWA behavior (HTTPS, caching rules, update strategy).
10. Security headers posture (CSP, clickjacking, nosniff, referrer policy) in app or at the edge.

## High-signal scanning patterns

- Raw HTML / XSS escape hatches: `dangerouslySetInnerHTML`, `__html:`; markdown HTML passthrough flags `rehype-raw`, `allowDangerousHtml`, `sanitize: false`.
- DOM XSS sinks: `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `DOMParser`, `createContextualFragment`.
- Dangerous JS execution: `eval(`, `new Function(`, `setTimeout("`, `setInterval("`.
- Untrusted URL injection / navigation: `href={` / `src={` with untrusted values; `window.location`, `location.href`, `window.open`, `navigate(`; query params `next`, `returnTo`, `redirect`.
- Token/session risk: `localStorage.setItem`, `sessionStorage.setItem`, `getItem(` with `token`, `jwt`, `refresh`.
- Cookie/CSRF coupling: `credentials: 'include'`, `withCredentials: true` on state-changing requests without CSRF headers.
- Third-party scripts: `<script src=...>` in `public/index.html`; tag manager snippets and dynamic script insertion.
- Service workers: `navigator.serviceWorker.register`, Workbox usage, custom `fetch` handlers.
- postMessage: `postMessage(` with `*`, missing `event.origin` checks.
- Supply chain: missing lockfile, CI uses `npm install`, no audit step, risky postinstall scripts.

Always confirm: data origin (untrusted vs trusted); sink type (React escape hatch vs DOM sink vs navigation vs storage); protective controls present (sanitization, allowlists, CSP/Trusted Types, CSRF tokens, headers, governance).

## Per-rule detection hints

- **REACT-CONFIG-001** — Search `REACT_APP_`, `VITE_`, `NEXT_PUBLIC_`, `process.env.`, `import.meta.env.`; `apiKey`, `secret`, `token`, `private`, `password`, `client_secret`. Inspect `public/` for runtime config JSON.
- **REACT-XSS-001** — Grep `dangerouslySetInnerHTML`, `__html:`; trace the HTML string's origin (API/CMS/URL/localStorage).
- **REACT-XSS-002 / REACT-DOM-001** — Grep DOM sinks: `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `DOMParser`, `createContextualFragment`, `Range().createContextualFragment`.
- **REACT-URL-001** — Search `href={`, `src={`, `window.location`, `location.href`, `window.open`, `navigate(`, `redirectTo`, `returnTo`, `next=`; track whether the value derives from URL/query/storage/API.
- **REACT-MARKUP-001** — Search `marked`, `markdown-it`, `react-markdown`, `rehype-raw`, `sanitize: false`, `allowDangerousHtml`; `dangerouslySetInnerHTML` used with markdown output.
- **REACT-TT-001** — Search `trustedTypes.createPolicy`; CSP directives `require-trusted-types-for`, `trusted-types`; remaining DOM sinks (REACT-DOM-001).
- **REACT-CSP-001** — CSP in server/CDN config, headers on `index.html` responses, or framework config. If absent in repo, mark "verify at edge".
- **REACT-SRI-001** — In `public/index.html`, templates, SSR wrappers: `<script src=`, `<link rel="stylesheet" href=`; tag manager snippets (GTM, Segment, etc.); scripts loaded dynamically in runtime JS.
- **REACT-3P-001** — Vendor snippets (GTM, Segment, Hotjar, FullStory, etc.); dynamic insertion: `document.createElement('script')`, `.src = ...`, `.appendChild(script)`.
- **REACT-AUTH-001** — Grep `localStorage.`, `sessionStorage.`, `setItem(`, `getItem(`, `token`, `jwt`, `refresh`; "remember me" storing tokens persistently.
- **REACT-CSRF-001** — Enumerate state-changing calls: is `credentials: 'include'` / `withCredentials: true` used? Is a CSRF token header included (e.g. `X-CSRF-Token`)? Search "csrf" utilities; if absent, treat as suspicious.
- **REACT-AUTHZ-001** — UI gating around sensitive actions; verify server endpoints enforce authorization. Frontend-only audit: report "client checks are not security; verify backend".
- **REACT-NET-001** — `fetch(` / `axios(` where first argument or `baseURL` derives from query params, localStorage, API responses, postMessage; `credentials: 'include'`, `withCredentials: true`.
- **REACT-REDIRECT-001** — Search `next`, `returnTo`, `redirect`, `window.location`, `navigate(`; trace redirect target origin.
- **REACT-SW-001** — `navigator.serviceWorker.register`; `workbox`, `precacheAndRoute`, custom `fetch` handlers; caching patterns (`caches.open`, `cache.put`, `respondWith`).
- **REACT-HEADERS-001** — Server/CDN config in repo (nginx, Cloudflare, Vercel config, etc.). If absent, flag "verify at runtime/edge".
- **REACT-POSTMSG-001** — Search `postMessage(`, `addEventListener('message'`; check origin checks and safe handling.
- **REACT-FILE-001** — Upload components and preview logic: `input type="file"`, `FileReader`, `URL.createObjectURL`, `<iframe>`, `<object>`, `<embed>`; trace where uploaded content is later displayed.
- **REACT-SUPPLY-001** — Lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`); CI `npm install` vs `npm ci`; `postinstall` scripts and suspicious build steps.
