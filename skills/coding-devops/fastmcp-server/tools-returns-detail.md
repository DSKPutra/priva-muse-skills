# FastMCP Tools — Return Values in Detail

Detail for `references/server/tools.md`: media helpers, structured-content examples, output schemas, `ToolResult`, and custom serialization.

## Content blocks

Return values convert to MCP content blocks automatically:

- `str` → `TextContent`
- `bytes` → base64-encoded `BlobResourceContents` within an `EmbeddedResource`
- `fastmcp.utilities.types.Image` → `ImageContent`
- `fastmcp.utilities.types.Audio` → `AudioContent`
- `fastmcp.utilities.types.File` → base64-encoded `EmbeddedResource`
- MCP SDK content blocks → sent as-is
- A list of any of the above → each item converted by these rules
- `None` → empty response

### Media helper classes

`Image`, `Audio`, and `File` from `fastmcp.utilities.types` auto-convert only when returned directly or as part of a list:

```python
from fastmcp.utilities.types import Image, Audio, File

@mcp.tool
def get_chart() -> Image:
    """Generate a chart image."""
    return Image(path="chart.png")

@mcp.tool
def get_multiple_charts() -> list[Image]:
    """Return multiple charts."""
    return [Image(path="chart1.png"), Image(path="chart2.png")]

return Image(path="chart.png")                       # automatic
return [Image(path="chart1.png"), "text content"]    # automatic
return {"image": Image(path="chart.png")}            # NOT automatic
return {"image": Image(path="chart.png").to_image_content()}  # manual, for nested use
```

Each helper accepts `path=` or `data=` (mutually exclusive): `path` is a file path (string or `Path`), MIME type detected from extension; `data` is raw bytes and requires `format=` for the MIME type; `format` optionally overrides (e.g. `"png"`, `"wav"`, `"pdf"`); `name` is an optional name for `File` when using `data=`; `annotations` optionally carries MCP annotations for the content.

## Structured output

The 2025-06-18 MCP spec introduced [structured content](https://modelcontextprotocol.io/specification/2025-06-18/server/tools#structured-content): a JSON object sent alongside traditional content, which clients can deserialize back to Python objects. FastMCP creates it automatically when the return value has a JSON object representation:

- Object-like results (`dict`, Pydantic models, dataclasses) always become structured content, even without an output schema.
- Non-object results (`int`, `str`, `list`, `set`) become structured content only when an output schema exists to validate/serialize them.
- All results always also become traditional content blocks for backward compatibility.

Dictionary example:

```python
@mcp.tool
def get_user_data(user_id: str) -> dict:
    """Get user data."""
    return {"name": "Alice", "age": 30, "active": True}
```

MCP result: `content` holds a text block with the JSON string `{"name": "Alice", "age": 30, "active": true}` (pretty-printed), and `structuredContent` holds `{"name": "Alice", "age": 30, "active": true}`.

Primitives and collections need a return annotation for structured content. Without one, only `content` is produced (`{"content": [{"type": "text", "text": "8"}]}`). With `-> int`, FastMCP wraps the value as `{"result": 8}` in `structuredContent`, since structured output requires an object-type root.

Typed models give detailed schemas. A dataclass:

```python
from dataclasses import dataclass
from fastmcp import FastMCP

mcp = FastMCP()

@dataclass
class Person:
    name: str
    age: int
    email: str

@mcp.tool
def get_user_profile(user_id: str) -> Person:
    """Get a user's profile information."""
    return Person(name="Alice", age=30, email="alice@example.com")
```

generates an output schema with `name`/`email` as `{"title": ..., "type": "string"}`, `age` as `{"title": "Age", "type": "integer"}`, `required: ["name", "age", "email"]`, `title: "Person"`, `type: "object"`; the result carries the JSON text in `content` and the object in `structuredContent`.

## Output schemas

Also from the 2025-06-18 MCP spec ([output schema](https://modelcontextprotocol.io/specification/2025-06-18/server/tools#output-schema)). Return type annotations auto-generate JSON schemas describing the expected output; schema generation works for basic types, collections, union types, Pydantic models, TypedDict structures, and dataclasses. For primitive returns (`int`, `str`, `bool`) the generated schema wraps the value under `"result"` with `"x-fastmcp-wrap-result": true`, e.g. `{"type": "object", "properties": {"result": {"type": "integer"}}, "x-fastmcp-wrap-result": true}` and structured output `{"result": 8}`.

Override the generated schema with a custom `output_schema`:

```python
@mcp.tool(output_schema={
    "type": "object",
    "properties": {
        "data": {"type": "string"},
        "metadata": {"type": "object"}
    }
})
def custom_schema_tool() -> dict:
    """Tool with custom output schema."""
    return {"data": "Hello", "metadata": {"version": "1.0"}}
```

Constraints: output schemas must be object types (`"type": "object"`); if one is provided, the tool must return structured output matching it; structured output without an output schema is possible via `ToolResult`.

## `ToolResult` and metadata

Return a `ToolResult` for explicit control over content, structured data, and metadata. FastMCP does not auto-wrap or transform it, and it works with or without an output schema.

```python
from fastmcp.tools.tool import ToolResult
from mcp.types import TextContent

@mcp.tool
def advanced_tool() -> ToolResult:
    """Tool with full control over output."""
    return ToolResult(
        content=[TextContent(type="text", text="Human-readable summary")],
        structured_content={"data": "value", "count": 42},
        meta={"execution_time_ms": 145}
    )
```

- `content` — traditional content blocks clients display. A string (auto-converted to `TextContent`), a list of MCP content blocks (e.g. `TextContent`, `ImageContent(type="image", data="base64...", mimeType="image/png")`), or any serializable value (converted to a JSON string). At least one of `content` or `structured_content` must be provided.
- `structured_content` — a dict matching the tool's output schema, or `None`. If only `structured_content` is provided, it is also used as `content` (converted to a JSON string). Example: `ToolResult(content="Found 3 users", structured_content={"users": [{"name": "Alice"}, {"name": "Bob"}]})`.
- `meta` — runtime metadata about execution (performance metrics, debugging, client-specific data), e.g. `{"execution_time_ms": 145, "model_version": "2.1", "confidence": 0.95}`. Distinct from `@mcp.tool(meta={...})`, which is static metadata about the tool definition itself.

## Custom serialization

For YAML, Markdown tables, or other formats, return `ToolResult` with the serialized content, making serialization explicit in the tool's code:

```python
import yaml
from fastmcp import FastMCP
from fastmcp.tools.tool import ToolResult

mcp = FastMCP("MyServer")

@mcp.tool
def get_config() -> ToolResult:
    """Returns configuration as YAML."""
    data = {"api_key": "<placeholder>", "debug": True, "rate_limit": 100}
    return ToolResult(
        content=yaml.dump(data, sort_keys=False),
        structured_content=data
    )
```

For reusable serialization across tools, create a wrapper decorator that returns `ToolResult`; this composes with logging, validation, and caching and keeps serialization visible at the tool definition. Complete example: https://github.com/jlowin/fastmcp/blob/main/examples/custom_tool_serializer_decorator.py
