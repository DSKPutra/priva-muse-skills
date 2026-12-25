# Express security spec — sources

Companion to `javascript-express-web-server-security.md`. Open this to verify a rule against its primary source or to refresh the spec. Sources accessed 2026-01-27.

## Express documentation

- Production Best Practices — Security (Helmet, fingerprinting, cookies/sessions, CSRF context, brute force, dependencies, open redirects, input validation responsibility): https://expressjs.com/en/advanced/best-practice-security.html
- Behind Proxies (`trust proxy`, `X-Forwarded-*` spoofing, `req.ip`/`req.hostname`/`req.protocol`): https://expressjs.com/en/guide/behind-proxies.html
- Express 5.x API Reference (body parsers and limits, `express.static`, `res.sendFile`/`res.download`, `res.redirect`, `res.cookie`, `res.locals` warning): https://expressjs.com/en/5x/api.html
- Error Handling (default handler, production behavior): https://expressjs.com/en/guide/error-handling.html
- express-session middleware (cookie flags, secret rotation, session regeneration/fixation, MemoryStore warning, cookie-session visibility): https://expressjs.com/en/resources/middleware/session.html
- Express package versions: https://www.npmjs.com/package/express
- Open-redirect advisory CVE-2024-29041: https://nvd.nist.gov/vuln/detail/CVE-2024-29041

## Node.js and npm

- Node.js Security Best Practices (HTTP DoS and reverse proxies/timeouts, inspector exposure and DNS rebinding, `insecureHTTPParser` and request smuggling): https://nodejs.org/en/learn/getting-started/security-best-practices
- npm audit: https://docs.npmjs.com/cli/v9/commands/npm-audit/

## OWASP Cheat Sheet Series

- Nodejs Security (query parameter pollution/type confusion, body size limits, brute-force precautions, NoSQL sanitization): https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html
- Session Management (cookie flags and lifetimes): https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- CSRF Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- XSS Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- Input Validation: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
- SQL Injection Prevention: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- OS Command Injection Defense: https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html
- SSRF Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
- File Upload: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- Unvalidated Redirects and Forwards: https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html
- HTTP Headers: https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html
