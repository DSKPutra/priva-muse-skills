# Tools

> Expose functions as executable capabilities for your MCP client.

Tools are Python functions exposed to an LLM through MCP, letting it query databases, call APIs, calculate, or access files beyond its training data. The client sends parameters based on the tool's schema, FastMCP validates them against the function signature, the function executes, and the result returns to the LLM.

## The `@tool` Decorator

```python
from fastmcp import FastMCP

mcp = FastMCP(name="CalculatorServer")

@mcp.tool
def add(a: int, b: int) -> int:
    """Adds two integer numbers together."""
    return a + b
```

Registration automatically uses the function name as the tool name, the docstring as the description, generates an input schema from parameters and type annotations, and handles validation and error reporting. Functions with `*args` or `**kwargs` are not supported: FastMCP cannot generate a complete parameter schema for variable argument lists.

Decorator arguments override the inferred values: `name` (explicit tool name), `description` (if set, the docstring is ignored for this purpose), `tags` (set of strings for organization/filtering by server and some clients), `meta` (passed to the client as the tool object's `meta` field, e.g. for versioning), `icons` (list of icon representations; see Icons), `annotations` (`ToolAnnotations` or dict; see Annotations below), `timeout` (seconds; exceeding it returns an MCP error), and `version` (version identifier; see Versioning). The `enabled` boolean is deprecated in v3.0.0 — use `mcp.enable()` / `mcp.disable()` instead.

For instance or class methods, `@mcp.tool` registers immediately and would expose `self`/`cls` as required parameters. Use the standalone `@tool()` from `fastmcp.tools` to attach metadata, then register the bound method with `mcp.add_tool(calc.multiply)`; the schema then contains only the real parameters.

Both `async def` and `def` tools work. Sync tools run in a threadpool, so they do not block the event loop and concurrent calls proceed even during blocking operations. Prefer async for I/O-bound work (network, database); use sync for synchronous libraries or simple operations.

## Arguments

The input schema comes from the signature and type annotations: parameters without defaults are required, those with defaults are optional.

```python
@mcp.tool
def search_products(
    query: str,                   # required
    max_results: int = 10,        # optional
    category: str | None = None   # optional, may be None
) -> list[dict]:
    """Search the product catalog."""
    ...
```

Supported annotations include basic types (`int`, `float`, `str`, `bool`), `bytes`, `datetime`/`date`/`timedelta` (ISO strings), collections (`list[str]`, `dict[str, int]`, `set[int]`), optional and union types, `Literal`/`Enum`, `Path`/`UUID` (auto-converted from strings), Pydantic models, and all other Pydantic field types. Watch for:

- `bytes` accepts raw strings, not auto-decoded base64; for base64 use `str` plus `base64.b64decode()`.
- Enum clients send values (`"red"`), not names (`"RED"`); the function receives the member.
- Pydantic model parameters must be JSON objects (dicts), not stringified JSON — even under flexible validation.

FastMCP dereferences `$ref` entries in tool schemas at serve-time via middleware, inlining shared Pydantic types for clients without full JSON Schema reference support (e.g. VS Code Copilot, Claude Desktop); stored schemas keep `$ref` intact. Opt out with `FastMCP("my-server", dereference_schemas=False)` for smaller schemas when clients handle `$ref`.

Validation is flexible by default: Pydantic coerces compatible inputs (`"10"` → `int`, `"true"` → `bool`, list elements, model fields), which suits LLM clients; invalid values (`"abc"` for `int`) still fail. `FastMCP("StrictServer", strict_input_validation=True)` instead validates against the exact JSON Schema via the MCP SDK and rejects any type mismatch. The default is recommended for most cases.

Parameter metadata: `Annotated[str, "description"]` is shorthand for `Field(description=...)` (single string only). Use `Annotated[..., Field(description=..., ge=1, le=2000)]` for constraints — `Field` supports `description`, `ge`/`gt`/`le`/`lt`, `min_length`/`max_length`, `pattern`, and `default`. `Field` as the default value also works, but `Annotated` is preferred.

Hide parameters from the LLM with dependency injection: `user_id: str = Depends(get_user_id)` (from `fastmcp.dependencies`) is injected at runtime and excluded from the schema — use it for user IDs, credentials, or database connections. See Custom Dependencies.

## Return Values

Tools return two complementary formats: traditional content blocks and structured output (machine-readable JSON, from the 2025-06-18 MCP spec). Return type annotations generate output schemas that validate structured data and let clients deserialize results.

Content-block conversion is automatic: `str` → `TextContent`; `bytes` → base64 `BlobResourceContents` in an `EmbeddedResource`; `fastmcp.utilities.types.Image`/`Audio`/`File` → `ImageContent`/`AudioContent`/base64 `EmbeddedResource`; MCP SDK blocks as-is; lists item by item; `None` → empty response. Media helpers auto-convert only when returned directly or in a list — inside a dict, convert manually, e.g. `Image(path="chart.png").to_image_content()`. Helpers take `path=` (MIME from extension) xor `data=` (raw bytes, requires `format=` for the MIME type; `format` otherwise overrides it), plus optional `name` (`File` with `data=`) and `annotations`.

Structured-content rules:

- Object-like results (`dict`, Pydantic models, dataclasses) always become structured content, even without an output schema.
- Non-object results (`int`, `str`, `list`, `set`) become structured content only with an output schema (i.e. a return annotation); without one, only `content` is produced.
- All results always also become content blocks for backward compatibility.
- Primitive returns wrap as `{"result": value}` (schema marked `x-fastmcp-wrap-result: true`), since structured output requires an object root.

Output schemas auto-generate from return annotations (basic types, collections, unions, Pydantic models, TypedDict, dataclasses — field definitions become detailed schemas). Override with `@mcp.tool(output_schema={...})`. Schemas must be `"type": "object"`, and if one is provided the tool must return matching structured output; structured output without a schema is possible via `ToolResult`.

For full control return `ToolResult` (from `fastmcp.tools.tool`): FastMCP does not auto-wrap or transform it, with or without an output schema. `content` is a string (→ `TextContent`), a list of content blocks, or any serializable value (→ JSON string); `structured_content` is a dict or `None`, and if given alone it also serves as `content`; at least one of the two is required. `meta` carries runtime execution metadata (timing, model version) — distinct from the decorator's static `meta`. Custom serialization (YAML, Markdown) is done by returning `ToolResult(content=<serialized>, structured_content=data)`; a wrapper decorator makes it reusable across tools.

## Error Handling

Raise standard exceptions (`ValueError`, `TypeError`, `FileNotFoundError`, custom) or FastMCP's `ToolError` (from `fastmcp.exceptions`). By default all exceptions are logged and returned to the client LLM as MCP errors with details. With `FastMCP(name="SecureServer", mask_error_details=True)`, only `ToolError` messages include details — they are always sent regardless of the setting — and other exceptions become a generic message.

## Timeouts

`@mcp.tool(timeout=30.0)` limits foreground execution; tools must opt in, as there is no server-level default. On timeout the client receives an MCP error with code `-32000` naming the tool and how long it ran, processing stops, and FastMCP logs a warning suggesting task mode. Sync and async tools both support it (sync: the whole threadpool operation).

The timeout does not apply to background tasks (`task=True`), which run in a Docket worker. There, use Docket's `Timeout` dependency in the signature, e.g. `timeout: Timeout = Timeout(timedelta(minutes=10))`. For known long-running operations prefer `task=True`: work offloads to distributed workers and clients poll for progress.

## Component Visibility

Disabled tools do not appear in `list_tools` and cannot be called. Control them server-side by key or tag: `mcp.disable(keys={"tool:admin_action"})`, `mcp.disable(tags={"admin"})`, or allowlist mode `mcp.enable(tags={"public"}, only=True)`. See Visibility for key formats, tag filtering, and provider-level control.

## MCP Annotations

Annotations (dict or `ToolAnnotations` via the `annotations` parameter) tell client applications how a tool behaves without consuming LLM prompt context. They are advisory hints, not security boundaries, and must accurately represent the tool.

| Annotation | Type | Default | Purpose |
|---|---|---|---|
| `title` | string | — | Display name for user interfaces |
| `readOnlyHint` | boolean | false | Only reads, does not modify its environment |
| `destructiveHint` | boolean | true | Non-readonly changes may be destructive |
| `idempotentHint` | boolean | false | Repeated identical calls have no additional effect |
| `openWorldHint` | boolean | true | Interacts with external entities; false = closed domain |

`readOnlyHint` matters most: clients may skip confirmation prompts, allow broader access, and batch/cache more aggressively (ChatGPT skips confirmations for read-only tools in Chat mode; Claude uses hints for safety/execution decisions). Mark retrieval, calculation, and status tools read-only; for writes (database, notifications, create/update/delete, workflows) omit it or set `False`, and set `destructiveHint=True` for irreversible operations.

## Notifications

FastMCP sends `notifications/tools/list_changed` when tools are added, removed, enabled, or disabled — but only within an active MCP request context (e.g. from within a tool), not during server initialization. Clients handle it with a message handler to refresh their tool lists without polling.

## Accessing the MCP Context

Add a parameter typed `Context` (from `fastmcp`) to reach MCP features: logging (`ctx.debug()`/`info()`/`warning()`/`error()`), `ctx.report_progress(progress, total)`, `ctx.read_resource(uri)`, LLM sampling via `ctx.sample(...)`, and `ctx.request_id` / `ctx.client_id`. See the Context documentation for full capabilities.

## Server Behavior

Duplicate names follow `on_duplicate_tools` on the `FastMCP` instance: `"warn"` (default; log and replace), `"error"` (raise `ValueError`), `"replace"` (silently replace), `"ignore"` (keep the original). Remove a tool with `mcp.local_provider.remove_tool("name")`. Tools also support versioning — multiple implementations under one name, clients automatically receiving the highest version; see Versioning.

Fetch the complete documentation index at https://gofastmcp.com/llms.txt to discover all available pages before exploring further.

## Detail Files

- `~/workspace/custom-skills/fastmcp-server/tools-arguments-detail.md` — full type-annotation table, `$ref` dereferencing, strict vs flexible validation comparison, `Annotated`/`Field` metadata examples, and hiding parameters with `Depends()`. Open with `muse.read` when writing tool signatures or debugging validation.
- `~/workspace/custom-skills/fastmcp-server/tools-returns-detail.md` — media helper details, structured-content and output-schema examples (dict, primitive wrapping, dataclass), `ToolResult` fields, and custom serialization. Open with `muse.read` when shaping tool return values.
- `~/workspace/custom-skills/fastmcp-server/tools-operations-detail.md` — decorator argument reference, methods and async examples, timeouts vs Docket background tasks, visibility, annotation-hint usage and client behaviour, notifications, `Context` example, duplicates/removal, and versioning. Open with `muse.read` when configuring tool registration or runtime behaviour.
