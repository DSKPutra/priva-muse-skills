# FastAPI Audit Detection and Remediation Detail

Companion to `python-fastapi-web-server-security.md`, which holds the normative rules. Open this file for an active audit, or when a rule's detection pattern or fix needs detail. Rule IDs and severities are defined in the main spec; they are not repeated here.

## Audit order

1. App entrypoints, deployment scripts, Dockerfiles, Procfiles, Helm/terraform.
2. ASGI server configuration (Uvicorn/Gunicorn), proxy settings, debug/reload settings.
3. FastAPI app configuration: docs exposure, middleware, trusted hosts, CORS.
4. Authn/authz design: dependencies, JWT/session handling, password storage.
5. Cookie/session usage and CSRF, if cookies are used.
6. Input validation and output shaping: Pydantic models, mass assignment, excessive data exposure.
7. Template rendering and XSS/SSTI, if HTML is served.
8. File handling: uploads, downloads, `StaticFiles`, Range support.
9. Injection: SQL, command execution, unsafe deserialization.
10. Outbound requests (SSRF), redirect handling, WebSocket security.

For every candidate finding, confirm four things before reporting: data origin (untrusted vs trusted), sink type (SQL/subprocess/files/template/http/redirect/WebSocket), protective controls present (validation, allowlists, middleware, edge controls), and installed dependency versions against vulnerable ranges. If a control might exist in infrastructure (reverse proxy, WAF, CDN, service mesh) but is not visible in app code, report it as "not visible in app code; verify at runtime/config" rather than as a confirmed absence.

## Detection hints and fixes by rule

### Deployment and app configuration

- **FASTAPI-DEPLOY-001** — Search `--reload`, `reload=True`, `watchfiles`, `fastapi dev`, and development run scripts; check Docker CMD/ENTRYPOINT, Procfile, systemd units, shell scripts. Reload is fine for local development; flag only a clear production entrypoint. Fix: stable Uvicorn/Gunicorn settings with explicit worker configuration.
- **FASTAPI-DEPLOY-002** — Search `debug=True`, `DEBUG = True`, environment flags mapped to debug; review exception middleware and error handlers. Fix: debug only in local dev/test, generic client errors, details logged internally.
- **FASTAPI-OPENAPI-001** — Look for `FastAPI(docs_url=..., redoc_url=..., openapi_url=...)` or defaults, plus reverse-proxy routing and allowlists for `/docs`, `/redoc`, `/openapi.json`. Fix: `docs_url=None`, `redoc_url=None`, `openapi_url=None` in production, or restrict access at the edge.
- **FASTAPI-HEADERS-001** — Search for middleware setting headers; check reverse-proxy/CDN config. Absence in app code means "verify at edge", not automatically a finding.
- **FASTAPI-CORS-001** — Inspect `CORSMiddleware` for `allow_origins=["*"]`, `allow_credentials=True`, `allow_origin_regex=".*"`, or reflected `Origin` without validation. Fix: explicit origin allowlist, minimal methods/headers, credentials off unless required.
- **FASTAPI-HOST-001** — Search `TrustedHostMiddleware`; trace `request.url`, `request.base_url`, and host-derived values into external URLs (password reset, callbacks). Fix: strict allowed-hosts list in production, enforced at the edge too where possible.
- **FASTAPI-PROXY-001** — Search `--proxy-headers`, `--forwarded-allow-ips`; trace security-sensitive use of `request.client.host`, `request.url.scheme`, `request.headers["x-forwarded-for"]`. Fix: proxy headers only behind a known proxy, `forwarded_allow_ips` restricted to it, Host allowlisting kept in place.
- **FASTAPI-LIMITS-001** — Identify upload and `multipart/form-data` endpoints; look for missing proxy limits (nginx `client_max_body_size`, ALB limits) and missing app-level size/field-count checks. Fix: strict body and multipart constraints; patched Starlette/python-multipart.

### Authentication, authorization, sessions

- **FASTAPI-AUTH-001** — Enumerate routers/endpoints; check protected ones include `Depends(...)`/`Security(...)` at router or endpoint level. `if user is None: raise ...` inside handlers signals scattered, missable checks. Fix: move auth into a dependency attached consistently.
- **FASTAPI-AUTH-002** — Search parameter names `token`, `api_key`, `key`, `secret`, `password`; look for query API-key security schemes without justification. Fix: Authorization header, rotate/shorten lifetimes, POST bodies for sensitive values.
- **FASTAPI-AUTH-003** — Search persisted `password=` fields and `hashlib.md5/sha1/sha256` applied to passwords; inspect response models for password/hash fields. Fix: Argon2id/bcrypt via an established library, re-hash-on-login upgrade path.
- **FASTAPI-AUTH-004** — Search `jwt.decode`, `python-jose`, `PyJWT`, `verify_signature`; check algorithm allowlist, `exp` validation, expiration length, `iss`/`aud` where multi-service or multi-tenant, and sensitive values in payloads.
- **FASTAPI-AUTHZ-001** — Enumerate endpoints accepting IDs in path/query/body; trace an ownership/ACL/tenant check for each. Compare response models against internal fields (roles, permissions, billing, hashes).
- **FASTAPI-SESS-001** — Inspect `SessionMiddleware(` parameters (`https_only`, `same_site`) and every `set_cookie(` call for Secure/HttpOnly/SameSite. `Secure` is conditional: required in production over TLS, omitted for local HTTP, ideally behind a toggle such as `SESSION_COOKIE_SECURE`. Prefer short lifetimes for high-privilege sessions.
- **FASTAPI-SESS-002** — Search `request.session[...] =` and equivalent assignments; identify what is stored. Signed is not encrypted, so tokens/PII in the cookie payload are findings.
- **FASTAPI-CSRF-001** — Enumerate non-GET routes, establish whether cookies carry auth, then look for CSRF token generation/verification or middleware. Header-token auth makes CSRF usually inapplicable; GET endpoints that change state amplify the risk either way.

### Validation, output, templates

- **FASTAPI-VALID-001** — Search `await request.json()`, `request.body()`, `dict`- or `Any`-typed bodies, `db.update(**payload)`, `Model(**payload)` with unfiltered input, and write models that silently accept unknown fields.
- **FASTAPI-RESP-001** — Look for `return user` where `user` is an ORM instance, missing `response_model` on sensitive resources, and DB models reused as response models. Fix: separate create/internal/public schemas.
- **FASTAPI-XSS-001** — Search template rendering and HTML string concatenation; review templates for unsafe/raw filters and unquoted attributes; check autoescaping and CSP. Pure JSON APIs still render HTML on error and docs pages.
- **FASTAPI-SSTI-001** — Grep Jinja `Environment.from_string`, `Template(...)` and equivalents; trace the template string's origin (request, DB, uploads, admin panels). Fix: non-executable substitution, or Jinja's sandbox environment plus strong isolation if untrusted templates are truly required.

### Files and uploads

- **FASTAPI-FILES-001** — Search `FileResponse(`, `StaticFiles(`, `open(` in routes; trace whether the path comes from untrusted input, and whether an uploads directory with HTML/JS/SVG is served inline. Fix: opaque file IDs mapped to server-side paths; attachment downloads for untrusted content.
- **FASTAPI-FILES-002** — Identify the Starlette version and all `FileResponse`/`StaticFiles` uses; check for rate limiting or CDN shielding on file endpoints. Fix: upgrade per advisory; edge caching/rate limiting.
- **FASTAPI-UPLOAD-001** — Find upload handlers, where files are written, whether original filenames become storage paths, and whether upload directories are directly exposed. Fix: allowlist plus content checks, server-generated names, safe serving, scanning/quarantine where applicable.

### Injection, outbound requests, redirects, WebSockets

- **FASTAPI-INJECT-001** — Grep SQL keywords in Python strings near `.execute(...)`, especially f-strings and `%` formatting; trace untrusted data into DB calls.
- **FASTAPI-INJECT-002** — Search `os.system`, `subprocess`, `Popen`, `shell=True`, `bash -c`/`sh -c`/PowerShell; trace request/DB data into them. Fix: library APIs, or a hard-coded command with allowlisted parameters, list-form args, and a `--` separator where supported.
- **FASTAPI-SSRF-001** — Search `requests`, `httpx`, `urllib`, `aiohttp` calls whose URL derives from a request or DB; identify `fetch`/`preview`/`proxy`/`webhook`/`import` endpoints. Check allowlists, private/metadata-range blocking, protocol restriction, timeouts, and redirect handling.
- **FASTAPI-REDIRECT-001** — Search `RedirectResponse(` and redirect logic; examine the target's source (`next`, `redirect`, `return_to`). Fix: relative paths or allowlisted domains, safe default fallback.
- **FASTAPI-WS-001** — Search `@app.websocket` / `websocket_endpoint`; inspect auth before sensitive operations, Origin checks, token parsing (query-string tokens leak), per-connection authorization, rate limits, and `ws://` in production configs.

### Supply chain

- **FASTAPI-SUPPLY-001** — Check `requirements.txt`, lockfiles, container images, and the runtime environment for actually installed versions of FastAPI, Starlette, Uvicorn, Pydantic, python-multipart, and auth/JWT libraries. Map file-serving and multipart features to those versions, and compare them against the fixed Starlette versions named in FASTAPI-SUPPLY-001 in the main spec (advisory links are in the sources detail file). Fix: upgrade to patched versions; add regression tests around the affected behavior.
