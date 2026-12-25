# Next.js Audit Playbook (detail for javascript-typescript-nextjs-web-server-security.md)

Open this when running an active audit/scan of a Next.js repo. The normative rules, severities, and fixes live in `javascript-typescript-nextjs-web-server-security.md`; this file holds the audit order, finding format, untrusted-input enumeration, and scanning heuristics.

## Active audit order

When the user asks to "scan", "audit", or "hunt for vulns", systematically search the codebase for violations of the spec, in this order:

1. Deployment entrypoints and environment (Dockerfiles, `package.json` scripts, hosting config).
2. Next.js config (`next.config.*`), Proxy/Middleware, routing patterns.
3. Authentication, sessions, cookies.
4. CSRF protections and state-changing endpoints (Server Actions, Route Handlers, API Routes).
5. XSS (React + CSP) and unsafe HTML rendering.
6. Cache/data-leak hazards (static rendering + caching + "use cache").
7. File handling (uploads/downloads) and path traversal.
8. Injection classes (SQL/ORM misuse, command execution, unsafe deserialization).
9. Outbound requests (SSRF).
10. Redirect handling (open redirects).
11. CORS and security headers.

Always confirm three things before reporting: data origin (untrusted vs trusted), sink type (HTML/DOM, SQL, subprocess, files, redirect, outbound HTTP), and protective controls present (schema validation, allowlists, middleware/proxy checks, authz helpers, edge protections).

## Finding format

For each issue found, output:

- Rule ID:
- Severity: Critical / High / Medium / Low
- Location: file path + function/route name + line(s)
- Evidence: the exact code/config snippet
- Impact: what could go wrong, who can exploit it
- Fix: safe change (prefer minimal diff)
- Mitigation: defense-in-depth if immediate fix is hard
- False positive notes: what to verify if uncertain

## Untrusted input (treat as attacker-controlled unless proven otherwise)

App Router:

- Route Handler params and request data: `context.params` (dynamic segments), search params (`request.url`, `new URL(request.url).searchParams`), `request.headers`, `request.cookies`, `await request.json()`, `await request.formData()`, `await request.text()`
- Dynamic APIs in Server Components/Server Functions: `headers()` and `cookies()` values

Pages Router:

- `req.query`, `req.cookies`, `req.body` in `pages/api/*` handlers

Plus:

- Anything from external systems (webhooks, third-party APIs, message queues)
- Any persisted user content (DB rows) that originated from users

## Scanning heuristics (high-signal patterns)

- Production misconfig: `next dev`, `NODE_ENV=development`, dev-only start commands (NEXT-DEPLOY-001)
- Secrets exposure: `.env` committed, `NEXT_PUBLIC_` on sensitive variables, `process.env` used in `"use client"` modules (NEXT-SECRETS-001/002)
- Auth coverage: `app/**/route.ts` or `pages/api/**` with no auth checks; `"use server"` actions with DB writes and no authz; `proxy.ts` / `middleware.ts` matchers that exclude sensitive routes (NEXT-AUTH-001/002, NEXT-ACTION-001)
- CSRF: cookie-auth POST/PUT/PATCH/DELETE with no token/origin checks; `serverActions.allowedOrigins` too broad (NEXT-CSRF-001)
- XSS: `dangerouslySetInnerHTML`, raw HTML markdown rendering, missing or overly permissive CSP (NEXT-XSS-001, NEXT-CSP-001)
- Caching/data leak: `dynamic = 'force-static'` on sensitive GET handlers; `use cache`, `cacheLife`, `unstable_cache` around user-specific data (NEXT-CACHE-001)
- Files: writing uploads under `public/`; `fs.readFile` / `path.join` with request input (NEXT-FILES-001, NEXT-PATH-001)
- SSRF: `fetch(userProvidedUrl)` from Route Handlers / Server Actions (NEXT-SSRF-001)
- Redirect: `redirect(searchParams.get('next'))`, `NextResponse.redirect(...)`, `res.redirect(req.query.next)` (NEXT-REDIRECT-001)
- CORS: wildcard origins, origin reflection, credentials + broad origins (NEXT-CORS-001)
- Limits: API routes with `bodyParser: false` and no raw-body verification for webhooks; `serverActions.bodySizeLimit` raised without justification (NEXT-LIMITS-001, NEXT-WEBHOOK-001)
- Dependency hygiene: old `next` versions that conflict with the support policy/advisories (NEXT-SUPPLY-001)
