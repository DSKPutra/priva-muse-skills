# FastAPI Security Spec Sources

Sources for `python-fastapi-web-server-security.md`, accessed 2026-01-27. Open this file when a rule needs its underlying reference. Pydantic references are to v2.12.x.

## Framework documentation

- FastAPI on PyPI (metadata, versioning): https://pypi.org/project/fastapi/
- FastAPI security first steps (Authorization Bearer conventions): https://fastapi.tiangolo.com/tutorial/security/first-steps/
- FastAPI dependencies reference (`Depends`, `Security`): https://fastapi.tiangolo.com/reference/dependencies/
- FastAPI `APIRouter` reference (router-level dependencies): https://fastapi.tiangolo.com/reference/apirouter/
- FastAPI response models and extra models: https://fastapi.tiangolo.com/tutorial/response-model/ and https://fastapi.tiangolo.com/tutorial/extra-models/
- FastAPI WebSockets: https://fastapi.tiangolo.com/advanced/websockets/
- Starlette on PyPI: https://pypi.org/project/starlette/
- Starlette WebSockets: https://starlette.dev/websockets/
- Uvicorn on PyPI: https://pypi.org/project/uvicorn/
- Pydantic documentation: https://docs.pydantic.dev/latest/
- Jinja sandbox: https://jinja.palletsprojects.com/en/stable/sandbox/

## Security standards and cheat sheets

- OWASP Session Management: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP CSRF Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP XSS Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- OWASP Mass Assignment: https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html
- OWASP API Security Top 10 (2023): https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- OWASP SQL Injection Prevention: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- OWASP OS Command Injection Defense: https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html
- OWASP SSRF Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP File Upload: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- OWASP Unvalidated Redirects and Forwards: https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html
- OWASP HTTP Security Response Headers: https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html
- OWASP WebSocket Security: https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html
- OWASP WSTG, server-side template injection: https://owasp.org/www-project-web-security-testing-guide/v41/4-Web_Application_Security_Testing/07-Input_Validation_Testing/18-Testing_for_Server_Side_Template_Injection
- OWASP WSTG, WebSockets: https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/11-Client-side_Testing/10-Testing_WebSockets

## Starlette advisories cited

- CVE-2023-29159, StaticFiles path traversal, fixed in 0.27.0: https://advisories.gitlab.com/pkg/pypi/starlette/CVE-2023-29159/
- CVE-2024-47874, multipart/form-data DoS, fixed in 0.40.0: https://advisories.gitlab.com/pkg/pypi/starlette/CVE-2024-47874/
- CVE-2025-62727, FileResponse Range-header DoS, fixed in 0.49.1: https://advisories.gitlab.com/pkg/pypi/starlette/CVE-2025-62727/
