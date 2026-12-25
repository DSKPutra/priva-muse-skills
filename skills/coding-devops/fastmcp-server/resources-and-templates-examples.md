# Resources & Templates — Extended Examples

Detail file for `references/server/resources-and-templates.md`, holding the full worked examples behind that summary. Snippets assume `import json` and an `mcp = FastMCP(...)` server unless shown otherwise.

## Decorator metadata

```python
import json
from fastmcp import FastMCP

mcp = FastMCP(name="DataServer")

@mcp.resource(
    uri="data://app-status",       # Explicit URI (required)
    name="ApplicationStatus",      # Custom name
    description="Provides the current status of the application.",
    mime_type="application/json",
    tags={"monitoring", "status"},
    meta={"version": "2.1", "team": "infrastructure"},
)
def get_application_status() -> str:
    """Ignored because description is provided above."""
    return json.dumps({"status": "ok", "uptime": 12345, "version": mcp.settings.version})
```

## Context

```python
import json
from fastmcp import FastMCP, Context

mcp = FastMCP(name="DataServer")

@mcp.resource("resource://system-status")
async def get_system_status(ctx: Context) -> str:
    """Provides system status information."""
    return json.dumps({"status": "operational", "request_id": ctx.request_id})

```

## Async resource (file read)

```python
import aiofiles
from fastmcp import FastMCP

mcp = FastMCP(name="DataServer")

@mcp.resource("file:///app/data/important_log.txt", mime_type="text/plain")
async def read_important_log() -> str:
    """Reads content from a specific log file asynchronously."""
    try:
        async with aiofiles.open("/app/data/important_log.txt", mode="r") as f:
            return await f.read()
    except FileNotFoundError:
        return "Log file not found."
```

## Resource classes and custom keys

```python
from pathlib import Path
from fastmcp import FastMCP
from fastmcp.resources import FileResource, TextResource, DirectoryResource

mcp = FastMCP(name="DataServer")

# Static file
readme_path = Path("./README.md").resolve()
if readme_path.exists():
    mcp.add_resource(FileResource(
        uri=f"file://{readme_path.as_posix()}",
        path=readme_path,
        name="README File",
        description="The project's README.",
        mime_type="text/markdown",
        tags={"documentation"},
    ))

# Predefined text
mcp.add_resource(TextResource(
    uri="resource://notice",
    name="Important Notice",
    text="System maintenance scheduled for Sunday.",
    tags={"notification"},
))

# Custom storage key (add_resource only, not the decorator):
# stored and accessed by the key, not the URI
mcp.add_resource(
    TextResource(uri="resource://common-notice", name="Special Notice",
                 text="This is a special notice with a custom storage key."),
    key="resource://custom-key",
)
mcp.add_resource(TextResource(uri="resource://special-data"), key="internal://data-v2")

# Directory listing (returns a JSON list of files)
data_dir_path = Path("./app_data").resolve()
if data_dir_path.is_dir():
    mcp.add_resource(DirectoryResource(
        uri="resource://data-files",
        path=data_dir_path,
        name="Data Directory Listing",
        description="Lists files available in the data directory.",
        recursive=False,  # True to list subdirectories
    ))
```

## Visibility and notifications

```python
from fastmcp import FastMCP

mcp = FastMCP("MyServer")

@mcp.resource("data://public", tags={"public"})
def get_public(): return "public"

@mcp.resource("data://secret", tags={"internal"})
def get_secret(): return "secret"

mcp.disable(keys={"resource:data://secret"})  # by key; sends list_changed in request context
mcp.disable(tags={"internal"})                # by tag
mcp.enable(tags={"public"}, only=True)        # allowlist mode
mcp.enable(keys={"resource:data://secret"})
# mcp.add_resource(...) also sends notifications/resources/list_changed,
# but only inside an active MCP request context, not during initialization.
```

## Templates

Annotated template with multiple parameters:

```python
@mcp.resource("repos://{owner}/{repo}/info",
              annotations={"readOnlyHint": True, "idempotentHint": True})
def get_repo_info(owner: str, repo: str) -> str:
    """Retrieves information about a GitHub repository."""
    return json.dumps({"owner": owner, "name": repo, "full_name": f"{owner}/{repo}",
                       "stars": 120, "forks": 48})
```

Requests: `repos://jlowin/fastmcp/info`, `repos://prefecthq/prefect/info`.

### Wildcard parameters

```python
@mcp.resource("files://{filename}")
def get_file(filename: str) -> str:
    """Only matches files://<single-segment>."""
    return f"File content for: {filename}"

@mcp.resource("path://{filepath*}")
def get_path_content(filepath: str) -> str:
    """Can match path://docs/server/resources.mdx."""
    return f"Content at path: {filepath}"

@mcp.resource("repo://{owner}/{path*}/template.py")
def get_template_file(owner: str, path: str) -> str:
    """Matches repo://jlowin/fastmcp/src/resources/template.py;
    the wildcard captures up to the literal /template.py."""
    return json.dumps({"owner": owner, "path": path + "/template.py",
                       "content": f"File at {path}/template.py in {owner}'s repository"})
```

### Query parameters and hidden defaults

```python
@mcp.resource("data://{id}{?format}")
def get_data(id: str, format: str = "json") -> str:
    """Retrieve data in specified format."""
    if format == "xml":
        return f"<data id='{id}' />"
    return f'{{"id": "{id}"}}'

@mcp.resource("api://{endpoint}{?version,limit,offset}")
def call_api(endpoint: str, version: int = 1, limit: int = 10, offset: int = 0) -> str:
    """Call API endpoint with pagination (values coerced from type hints)."""
    return json.dumps({"endpoint": endpoint, "version": version, "limit": limit,
                       "offset": offset, "results": fetch_results(endpoint, version, limit, offset)})

@mcp.resource("files://{path*}{?encoding,lines}")
def read_file(path: str, encoding: str = "utf-8", lines: int = 100) -> str:
    """Read file with optional encoding and line limit."""
    return read_file_content(path, encoding, lines)

# Hidden default: clients CAN override max_results via query string
@mcp.resource("search://{query}{?max_results}")
def search_configurable(query: str, max_results: int = 10) -> str:
    return json.dumps({"query": query, "limit": max_results})

# Clients CANNOT override max_results (not in the URI template)
@mcp.resource("search://{query}")
def search_fixed(query: str, max_results: int = 10) -> str:
    return json.dumps({"query": query, "limit": max_results})
```

Requests: `data://123` (format `"json"`), `data://123?format=xml`, `api://users?version=2&limit=50` (offset stays 0), `files://src/main.py?encoding=ascii&lines=50`.

### Multiple templates for one function

```python
def lookup_user(name: str | None = None, email: str | None = None) -> str:
    """Look up a user by either name or email."""
    if email:
        return find_user_by_email(email)  # pseudocode
    elif name:
        return find_user_by_name(name)  # pseudocode
    return json.dumps({"error": "No lookup parameters provided"})

mcp.resource("users://email/{email}")(lookup_user)
mcp.resource("users://name/{name}")(lookup_user)
```

Requests: `users://email/alice@example.com` (name=None), `users://name/Bob` (email=None).

## Error handling

```python
from fastmcp import FastMCP
from fastmcp.exceptions import ResourceError

mcp = FastMCP(name="DataServer", mask_error_details=True)

@mcp.resource("resource://safe-error")
def fail_with_details() -> str:
    # ResourceError contents are always sent to clients,
    # regardless of mask_error_details
    raise ResourceError("Unable to retrieve data: file not found")

@mcp.resource("resource://masked-error")
def fail_with_masked_details() -> str:
    # Masked to a generic message when mask_error_details=True
    raise ValueError("Sensitive internal file path: /etc/secrets.conf")

@mcp.resource("data://{id}")
def get_data_by_id(id: str) -> str:
    """Templates follow the same error handling."""
    if id == "secure":
        raise ValueError("Cannot access secure data")
    elif id == "missing":
        raise ResourceError("Data ID 'missing' not found in database")
    return json.dumps({"id": id, "value": "data"})
```

## Duplicate resources

```python
from fastmcp import FastMCP

mcp = FastMCP(name="ResourceServer", on_duplicate_resources="error")

@mcp.resource("data://config")
def get_config_v1(): return '{"version": 1}'

# Registering "data://config" again raises ValueError under "error".
```
