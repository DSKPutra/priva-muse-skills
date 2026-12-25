# Resources & Templates

> Expose data sources and dynamic content generators to your MCP client.

Resources are read-only data or files an MCP client can read; resource templates generate resources dynamically from parameters in the URI. Both are defined primarily with the `@mcp.resource` decorator.

When a client requests a URI (`resources/read`), FastMCP finds the definition, executes the function if it is dynamic, and returns the content (text, JSON, or binary). This gives LLMs access to files, database content, configuration, and generated information. Functions are lazy: they run only when their URI is requested.

## Defining a resource

```python
import json
from fastmcp import FastMCP

mcp = FastMCP(name="DataServer")

@mcp.resource("resource://greeting")
def get_greeting() -> str:
    """Provides a simple greeting message."""
    return "Hello from FastMCP Resources!"

@mcp.resource("data://config")
def get_config() -> str:
    """Provides application configuration as JSON."""
    return json.dumps({"theme": "dark", "version": "1.2.0", "features": ["tools", "resources"]})
```

The first argument is the unique URI clients use to request the data. By default the resource name comes from the function name and the description from its docstring.

### Decorator arguments

- `uri` (required): unique identifier for the resource.
- `name`: human-readable name; defaults to the function name.
- `description`: explanation; defaults to the docstring, and overrides it when given.
- `mime_type`: content type. FastMCP often infers `text/plain` or `application/json`, but be explicit for non-text types.
- `tags`: set of strings to categorise the resource; used by the server and sometimes clients to filter or group resources, and by enable/disable (below).
- `icons`: optional list of icon representations for the resource or template; see the Icons reference.
- `annotations`: an `Annotations` object or dict (see Annotations below).
- `meta`: optional metadata passed through to the client as the `meta` field of the client-side resource object; use for custom metadata or versioning.
- `version`: optional version identifier; see Versioning below.
- `enabled`: deprecated in v3.0.0. Use `mcp.enable()` / `mcp.disable()` at the server level instead.

For instance or class methods, use the standalone `@resource` decorator and register the bound method; see Tools: Using with Methods for the pattern.

### Return values

Resource functions return one of three types:

- `str`: sent as `TextResourceContents`, `mime_type="text/plain"` by default.
- `bytes`: base64-encoded and sent as `BlobResourceContents`; specify a `mime_type` such as `"image/png"` or `"application/octet-stream"`.
- `ResourceResult`: full control over contents, MIME types, and metadata.

Serialize structured data (dicts, lists) to a JSON string with `json.dumps()` rather than returning it directly, so your type checker catches errors during development instead of at read time.

`ResourceResult` (from `fastmcp.resources`, with `ResourceContent`) supports multiple content items, per-item MIME types, and metadata at both levels:

```python
from fastmcp.resources import ResourceResult, ResourceContent

@mcp.resource("data://users")
def get_users() -> ResourceResult:
    return ResourceResult(
        contents=[
            ResourceContent(content='[{"id": 1}]', mime_type="application/json"),
            ResourceContent(content="# Users\n...", mime_type="text/markdown"),
        ],
        meta={"total": 1},
    )
```

- `ResourceResult(contents, meta=None)`: `contents` is a `str`/`bytes` (wrapped in a single `ResourceContent`) or a list of `ResourceContent` for multiple items or custom MIME types. `meta` is result-level metadata, included in the MCP response's `_meta` field. Shorthands: `ResourceResult("plain text")`, `ResourceResult(b"\x00\x01\x02")`.
- `ResourceContent(content, mime_type=None, meta=None)`: `content` is `str` or `bytes`; other types (dict, list, BaseModel) are automatically JSON-serialized. `mime_type` defaults to `text/plain` for strings, `application/octet-stream` for bytes, and `application/json` for serialized objects. `meta` is item-level metadata for the response `meta` field, e.g. Content Security Policy headers or caching hints.

### Visibility

Control which resources clients can see at the server level. Disabled resources do not appear in `list_resources` and cannot be read.

```python
mcp.disable(keys={"resource:data://secret"})  # by key
mcp.disable(tags={"internal"})                # by tag
mcp.enable(tags={"public"}, only=True)        # allowlist: only these tags
```

See the Visibility reference for the complete API, including key formats, tag-based filtering, and provider-level control.

### Context and async

Add a parameter annotated `Context` to a resource or template function to access MCP information and features, e.g. `ctx.request_id`:

```python
import json
from fastmcp import FastMCP, Context

mcp = FastMCP(name="DataServer")

@mcp.resource("resource://{name}/details")
async def get_details(name: str, ctx: Context) -> str:
    """Get details for a specific name."""
    return json.dumps({"name": name, "accessed_at": ctx.request_id})
```

See the Context reference for all its capabilities.

Both `async def` and regular `def` functions are supported; synchronous functions run in a threadpool so they do not block the event loop. Prefer async for I/O-bound work.

### Resource classes

For static or file/URL-sourced content, register a concrete `Resource` subclass directly with `mcp.add_resource()` instead of writing a function:

- `TextResource`: simple string content (`text=...`).
- `BinaryResource`: raw `bytes` content.
- `FileResource`: reads a local file path; handles text/binary modes and lazy reading. Typically `uri=f"file://{path.as_posix()}"`.
- `HttpResource`: fetches an HTTP(S) URL; requires `httpx`.
- `DirectoryResource`: lists a local directory, returning a JSON list of files; `recursive=True` includes subdirectories.
- `FunctionResource`: internal class used by `@mcp.resource`.

`add_resource()` also accepts a custom storage key, `mcp.add_resource(resource, key="internal://data-v2")`, in which case the resource is stored and accessed by that key instead of its URI. This is only available via `add_resource()`, not the decorator, where URIs are given explicitly.

### Notifications

FastMCP automatically sends `notifications/resources/list_changed` to connected clients when resources or templates are added, enabled, or disabled, so clients can refresh without polling. Notifications are sent only when the operation happens inside an active MCP request context (e.g. from within a tool); operations during server initialization do not trigger them. Clients handle them with a message handler.

### Annotations

The `annotations` parameter communicates behaviour to client applications without consuming LLM token context — whether a resource is read-only, its safety profile, and caching/access hints:

```python
@mcp.resource("data://config", annotations={"readOnlyHint": True, "idempotentHint": True})
def get_config() -> str: ...
```

- `readOnlyHint` (boolean, default `true`): the resource only provides data, without side effects.
- `idempotentHint` (boolean, default `true`): repeated reads have the same effect as a single read.

Annotations are advisory hints, not enforcement; make them accurately represent what the resource does.

## Resource templates

Templates use the same `@mcp.resource` decorator, with `{parameter_name}` placeholders in the URI and matching function arguments. They share the resource options (name, description, `mime_type`, tags, annotations, etc.) and generate a new resource per parameter set, on demand: registering `user://profile/{name}` lets clients request `user://profile/ford` or `user://profile/marvin` without registering each profile.

```python
@mcp.resource("weather://{city}/current")
def get_weather(city: str) -> str:
    """Provides weather information for a specific city."""
    return json.dumps({"city": city.capitalize(), "temperature": 22, "condition": "Sunny", "unit": "celsius"})
# weather://london/current, weather://paris/current
```

Functions with `*args` are not supported as templates. Unlike tools and prompts, templates do support `**kwargs`, because the URI template defines the parameter names collected as keyword arguments.

### RFC 6570 URI templates

FastMCP implements [RFC 6570 URI Templates](https://datatracker.ietf.org/doc/html/rfc6570): simple expansion, wildcard path parameters, and form-style query parameters.

**Wildcard parameters.** `{param}` matches a single path segment and does not cross `/`. `{param*}` matches multiple segments including slashes, capturing up to the next literal or parameter in the template, so one template can contain several wildcards. Use wildcards for file paths, hierarchical data, variable-length segments, and REST-like patterns. Each wildcard must be a named function parameter, and all required parameters must appear in the template.

```python
@mcp.resource("files://{filename}")        # files://<single-segment> only
def get_file(filename: str) -> str: ...

@mcp.resource("path://{filepath*}")        # path://docs/server/resources.mdx
def get_path_content(filepath: str) -> str: ...

@mcp.resource("repo://{owner}/{path*}/template.py")  # repo://jlowin/fastmcp/src/resources/template.py
def get_template_file(owner: str, path: str) -> str: ...
```

**Query parameters.** `{?param1,param2}` passes optional configuration without cluttering the path. Query parameters must be optional function parameters (with defaults); path parameters map to required parameters. Values are coerced to the type hints (`int`, `float`, `bool`, `str`).

```python
@mcp.resource("data://{id}{?format}")
def get_data(id: str, format: str = "json") -> str: ...
# data://123 -> format "json";  data://123?format=xml -> format "xml"

@mcp.resource("api://{endpoint}{?version,limit,offset}")
def call_api(endpoint: str, version: int = 1, limit: int = 10, offset: int = 0) -> str: ...
# api://users?version=2&limit=50 -> version=2, limit=50, offset=0
```

Wildcards and query parameters combine: `files://{path*}{?encoding,lines}` with `encoding: str = "utf-8"`, `lines: int = 100`.

To hide an optional parameter from clients entirely, omit it from the URI template: it always uses its default. Include it as a query parameter only when clients should be able to override it.

### Template parameter rules

1. Required function parameters (no default) must appear in the URI path template.
2. Query parameters (`{?param}`) must be optional, with default values.
3. All URI template parameters, path and query, must exist as function parameters.

An optional parameter may be a query parameter (client-overridable), omitted (hidden default), or used in alternative path templates. One function can serve several URI patterns by applying the decorator manually:

```python
mcp.resource("users://email/{email}")(lookup_user)  # users://email/alice@example.com
mcp.resource("users://name/{name}")(lookup_user)    # users://name/Bob
```

where `lookup_user(name: str | None = None, email: str | None = None)` handles either identifier.

## Error handling

Raise a standard Python exception (`ValueError`, `TypeError`, `FileNotFoundError`, custom exceptions) or FastMCP's `ResourceError` (`fastmcp.exceptions`). By default all exceptions, including details, are logged and converted into an MCP error response for the client LLM, so it can understand the failure and react.

To mask internal details, create the server with `mask_error_details=True`: only `ResourceError` messages then include details, and other exceptions become a generic message. `ResourceError` details are always sent, regardless of the setting, so use it for errors you intend clients to see. This applies to templates as well as resources.

## Duplicate resources

`on_duplicate_resources` at `FastMCP` initialization controls registering multiple resources or templates with the same URI:

- `"warn"` (default): log a warning; the new resource/template replaces the old one.
- `"error"`: raise `ValueError`, preventing the duplicate registration.
- `"replace"`: silently replace the existing resource/template.
- `"ignore"`: keep the original and ignore the new registration.

## Versioning

Resources and templates support versioning: multiple implementations under the same URI, with clients automatically receiving the highest version. See the Versioning reference for version comparison, retrieval, and migration patterns.

Documentation index: https://gofastmcp.com/llms.txt — use it to discover all available pages before exploring further.

## Detail Files

- `~/workspace/custom-skills/fastmcp-server/resources-and-templates-examples.md` — full worked examples beyond the patterns above: decorator metadata, `Context`, async file reads, resource classes and custom keys, visibility/notifications, annotated templates, wildcards, query parameters and hidden defaults, multiple templates for one function, error masking, and duplicate handling. Open it with `muse.read` when writing or adapting resource code.
