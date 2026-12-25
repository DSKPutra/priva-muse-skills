# FastMCP Tools — Decorator, Annotations, and Operations in Detail

Detail for `references/server/tools.md`: decorator arguments, methods, async, timeouts vs background tasks, annotation hints, notifications, context, and duplicate/removal behaviour.

## Decorator arguments

```python
@mcp.tool(
    name="find_products",           # custom tool name for the LLM
    description="Search the product catalog with optional category filtering.",
    tags={"catalog", "search"},     # tags for organization/filtering
    meta={"version": "1.2", "author": "product-team"}  # custom metadata
)
def search_products_implementation(query: str, category: str | None = None) -> list[dict]:
    """Internal description (ignored if description is provided above)."""
    return [{"id": 2, "name": "Another Product"}]
```

- `name` — explicit tool name exposed via MCP; defaults to the function name.
- `description` — description exposed via MCP; if set, the docstring is ignored for this purpose.
- `tags` — set of strings categorizing the tool; server and some clients can filter/group by them.
- `enabled` — boolean to enable/disable. **Deprecated in v3.0.0**; use `mcp.enable()` / `mcp.disable()` at server level (component visibility) instead.
- `icons` — optional list of icon representations; see the Icons documentation.
- `annotations` — optional `ToolAnnotations` object or dict (see Annotations below): `title` (human-readable), `readOnlyHint` (does not modify its environment), `destructiveHint` (may perform destructive updates), `idempotentHint` (repeated identical calls have no additional effect), `openWorldHint` (may interact with an open world of external entities; false means a closed domain).
- `meta` — optional meta information passed to the MCP client as the `meta` field of the client-side tool object; usable for custom metadata, versioning, or other application purposes.
- `timeout` — execution timeout in seconds; exceeding it returns an MCP error.
- `version` — optional version identifier; see the Versioning documentation.

## Using with methods

`@mcp.tool` registers immediately, which does not work with instance/class methods (`self`/`cls` would appear as required parameters). Use the standalone `@tool` decorator to attach metadata, then register the bound method:

```python
from fastmcp import FastMCP
from fastmcp.tools import tool

class Calculator:
    def __init__(self, multiplier: int):
        self.multiplier = multiplier

    @tool()
    def multiply(self, x: int) -> int:
        """Multiply x by the instance multiplier."""
        return x * self.multiplier

calc = Calculator(multiplier=3)
mcp = FastMCP()
mcp.add_tool(calc.multiply)  # schema has only 'x', not 'self'
```

## Async support

Both `async def` and `def` tools are supported. Synchronous tools run in a threadpool, so they do not block the event loop and multiple calls can execute concurrently even with blocking operations:

```python
import time
from fastmcp import FastMCP

mcp = FastMCP()

@mcp.tool
def slow_tool(x: int) -> int:
    """This sync function won't block other concurrent requests."""
    time.sleep(2)  # runs in threadpool, not on the event loop
    return x * 2
```

Async tools are still preferred for I/O-bound work (network, database) as they are more efficient than threadpool dispatch. Use sync tools with synchronous libraries or simple operations.

## Timeouts vs background tasks

`timeout` (seconds, float) limits foreground execution — a tool running directly in response to a client request — protecting against hangs from network issues or resource contention. Tools must opt in; there is no server-level default. On timeout the client receives an MCP error with code `-32000` and a message naming the tool and how long it ran, processing stops, and FastMCP logs a warning suggesting task mode. Both sync and async tools support timeouts; for sync tools the timeout covers the whole threadpool operation.

The `timeout` parameter does **not** apply to background tasks (`task=True`), which run in a Docket worker where it is not enforced. Use Docket's `Timeout` dependency in the signature instead:

```python
from datetime import timedelta
from docket import Timeout

@mcp.tool(task=True)
async def long_running_task(
    data: str,
    timeout: Timeout = Timeout(timedelta(minutes=10))
) -> str:
    """Task with a 10-minute timeout enforced by Docket."""
    ...
```

See https://chrisguidry.github.io/docket/dependencies/#task-timeouts for task timeouts and retries. For known long-running operations use `task=True`: background tasks offload to distributed workers and let clients poll for progress.

## Component visibility

Disabled tools do not appear in `list_tools` and cannot be called:

```python
from fastmcp import FastMCP

mcp = FastMCP("MyServer")

@mcp.tool(tags={"admin"})
def admin_action() -> str:
    """Admin-only action."""
    return "Done"

@mcp.tool(tags={"public"})
def public_action() -> str:
    """Public action."""
    return "Done"

mcp.disable(keys={"tool:admin_action"})  # by key
mcp.disable(tags={"admin"})              # by tag
mcp.enable(tags={"public"}, only=True)   # allowlist: only these tags enabled
```

See the Visibility documentation for the complete API: key formats, tag-based filtering, provider-level control.

## MCP annotations

Annotations communicate behaviour to client applications without consuming LLM prompt context: user-friendly titles, whether tools modify data/systems, safety profile, and external-system interaction. Pass them via the `annotations` parameter as a dict or `ToolAnnotations`:

```python
@mcp.tool(annotations={"title": "Calculate Sum", "readOnlyHint": True, "openWorldHint": False})
def calculate_sum(a: float, b: float) -> float:
    """Add two numbers together."""
    return a + b
```

The five standard annotations (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) and their defaults are tabled in `references/server/tools.md`. Annotations are advisory hints, not security boundaries; make them accurately represent what the tool does.

### Using annotation hints

Clients such as Claude and ChatGPT use hints to decide on confirmation prompts and presentation. `readOnlyHint` is the most used: read-only tools can skip confirmation prompts, get broader access, and be batched/cached more aggressively. Mark retrieval, calculation, and status-check tools that do not modify state:

```python
from fastmcp import FastMCP
from mcp.types import ToolAnnotations

mcp = FastMCP("Data Server")

@mcp.tool(annotations={"readOnlyHint": True})
def get_user(user_id: str) -> dict:
    """Retrieve user information by ID."""
    return {"id": user_id, "name": "Alice"}

@mcp.tool(annotations=ToolAnnotations(
    readOnlyHint=True,
    idempotentHint=True,   # same result for repeated calls
    openWorldHint=False    # only internal data
))
def search_products(query: str) -> list[dict]:
    """Search the product catalog."""
    return [{"id": 1, "name": "Widget", "price": 29.99}]

@mcp.tool()  # write operation: no readOnlyHint
def update_user(user_id: str, name: str) -> dict:
    """Update user information."""
    return {"id": user_id, "name": name, "updated": True}

@mcp.tool(annotations={"destructiveHint": True})
def delete_user(user_id: str) -> dict:
    """Permanently delete a user account."""
    return {"deleted": user_id}
```

For tools that write to databases, send notifications, create/update/delete resources, or trigger workflows, omit `readOnlyHint` or set it `False`; use `destructiveHint=True` for operations that cannot be undone. Client behaviour: ChatGPT skips confirmation prompts for read-only tools in Chat mode; Claude uses hints to understand safety profiles and make execution decisions.

## Notifications

FastMCP automatically sends `notifications/tools/list_changed` to connected clients when tools are added, removed, enabled, or disabled, so clients stay current without polling:

```python
@mcp.tool
def example_tool() -> str:
    return "Hello!"

mcp.add_tool(example_tool)               # sends notification
mcp.disable(keys={"tool:example_tool"})  # sends notification
mcp.enable(keys={"tool:example_tool"})   # sends notification
mcp.local_provider.remove_tool("example_tool")  # sends notification
```

Notifications are sent only when these operations occur within an active MCP request context (e.g. called from within a tool or other MCP operation), not during server initialization. Clients handle them with a message handler that refreshes their tool lists.

## Accessing the MCP context

Add a parameter typed `Context` to access logging, resources, progress, and sampling:

```python
from fastmcp import FastMCP, Context

mcp = FastMCP(name="ContextDemo")

@mcp.tool
async def process_data(data_uri: str, ctx: Context) -> dict:
    """Process data from a resource with progress reporting."""
    await ctx.info(f"Processing data from {data_uri}")
    resource = await ctx.read_resource(data_uri)
    data = resource[0].content if resource else ""
    await ctx.report_progress(progress=50, total=100)
    summary = await ctx.sample(f"Summarize this in 10 words: {data[:200]}")
    await ctx.report_progress(progress=100, total=100)
    return {"length": len(data), "summary": summary.text}
```

Context provides: logging (`ctx.debug()`, `ctx.info()`, `ctx.warning()`, `ctx.error()`), progress (`ctx.report_progress(progress, total)`), resource access (`ctx.read_resource(uri)`), LLM sampling (`ctx.sample(...)`), and request information (`ctx.request_id`, `ctx.client_id`). See the Context documentation for full capabilities.

## Duplicate and removed tools

Duplicate-name behaviour is set by `on_duplicate_tools` on the `FastMCP` instance:

```python
mcp = FastMCP(name="StrictServer", on_duplicate_tools="error")

@mcp.tool
def my_tool(): return "Version 1"
# Registering another 'my_tool' now raises ValueError
```

- `"warn"` (default): logs a warning, new tool replaces the old.
- `"error"`: raises `ValueError`, preventing duplicate registration.
- `"replace"`: silently replaces the existing tool.
- `"ignore"`: keeps the original, ignores the new registration.

Remove a tool dynamically through the local provider: `mcp.local_provider.remove_tool("calculate_sum")`.

## Versioning

Tools support versioning: multiple implementations under the same name, with clients automatically receiving the highest version. See the Versioning documentation for version comparison, retrieval, and migration patterns.
