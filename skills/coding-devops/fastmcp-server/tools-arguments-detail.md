# FastMCP Tools — Arguments in Detail

Detail for `references/server/tools.md`: full type table, validation comparison, and parameter-metadata examples.

## Supported type annotations

FastMCP supports all types Pydantic supports as fields, including Pydantic custom types.

| Type annotation | Example | Description |
|---|---|---|
| Basic types | `int`, `float`, `str`, `bool` | Simple scalar values |
| Binary data | `bytes` | Binary content (raw strings, not auto-decoded base64) |
| Date and time | `datetime`, `date`, `timedelta` | Date/time objects (ISO format strings) |
| Collection types | `list[str]`, `dict[str, int]`, `set[int]` | Collections of items |
| Optional types | `float \| None`, `Optional[float]` | Parameters that may be null/omitted |
| Union types | `str \| int`, `Union[str, int]` | Parameters accepting multiple types |
| Constrained types | `Literal["A", "B"]`, `Enum` | Parameters with specific allowed values |
| Paths | `Path` | File system paths (auto-converted from strings) |
| UUIDs | `UUID` | UUIDs (auto-converted from strings) |
| Pydantic models | `UserData` | Complex structured data with validation |

Specific behaviours:

- **Binary data:** `bytes` parameters accept raw strings without automatic base64 decoding. For base64 data, use `str` and decode manually with `base64.b64decode()`.
- **Enums:** clients send enum values (`"red"`), not names (`"RED"`). The function receives the Enum member (`Color.RED`).
- **Paths and UUIDs:** string inputs are automatically converted to `Path` and `UUID` objects.
- **Pydantic models:** must be provided as JSON objects (dicts), not stringified JSON, even with flexible validation. `{"user": {"name": "Alice"}}` works; `{"user": '{"name": "Alice"}'}` does not.

## Schema `$ref` dereferencing

FastMCP automatically dereferences `$ref` entries in tool schemas for MCP clients that do not fully support JSON Schema references (e.g. VS Code Copilot, Claude Desktop), inlining complex Pydantic models with shared types instead of `$defs` references. Dereferencing happens at serve-time via middleware, so stored schemas keep `$ref` intact and are only inlined when sent to clients. Opt out for smaller schemas when clients handle `$ref` correctly:

```python
mcp = FastMCP("my-server", dereference_schemas=False)
```

## Validation modes

Default: Pydantic flexible validation coerces compatible inputs (e.g. `"10"` for an `int`), which suits LLM clients that send string representations. `strict_input_validation=True` on the server instead uses the MCP SDK's built-in JSON Schema validation against the exact schema and rejects type mismatches:

```python
mcp = FastMCP("StrictServer", strict_input_validation=True)

@mcp.tool
def add_numbers(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

# strict: {"a": "10", "b": "20"} fails; default: coerced to integers
```

| Input | `strict_input_validation=False` (default) | `=True` |
|---|---|---|
| String integers (`"10"` for `int`) | Coerced to integer | Validation error |
| String floats (`"3.14"` for `float`) | Coerced to float | Validation error |
| String booleans (`"true"` for `bool`) | Coerced to boolean | Validation error |
| Lists with string elements (`["1", "2"]` for `list[int]`) | Elements coerced | Validation error |
| Pydantic model fields with type mismatches | Fields coerced | Validation error |
| Invalid values (`"abc"` for `int`) | Validation error | Validation error |

The default flexible mode is recommended for most use cases.

## Parameter metadata

Simple descriptions via `Annotated` shorthand (equivalent to `Field(description=...)`; only applied to `Annotated` types with a single string description):

```python
from typing import Annotated

@mcp.tool
def process_image(
    image_url: Annotated[str, "URL of the image to process"],
    resize: Annotated[bool, "Whether to resize the image"] = False,
    width: Annotated[int, "Target width in pixels"] = 800,
    format: Annotated[str, "Output image format"] = "jpeg"
) -> dict:
    """Process an image with optional resizing."""
    ...
```

Validation constraints and advanced metadata via Pydantic `Field` with `Annotated`:

```python
from typing import Annotated, Literal
from pydantic import Field

@mcp.tool
def process_image(
    image_url: Annotated[str, Field(description="URL of the image to process")],
    resize: Annotated[bool, Field(description="Whether to resize the image")] = False,
    width: Annotated[int, Field(description="Target width in pixels", ge=1, le=2000)] = 800,
    format: Annotated[Literal["jpeg", "png", "webp"], Field(description="Output image format")] = "jpeg"
) -> dict:
    """Process an image with optional resizing."""
    ...
```

`Field` can also be the default value, though the `Annotated` approach is preferred:

```python
@mcp.tool
def search_database(
    query: str = Field(description="Search query string"),
    limit: int = Field(10, description="Maximum number of results", ge=1, le=100)
) -> list:
    """Search the database with the provided query."""
    ...
```

`Field` features: `description` (shown to LLMs), `ge`/`gt`/`le`/`lt` constraints, `min_length`/`max_length` for strings/collections, `pattern` regex, `default`.

## Hiding parameters from the LLM

Inject runtime values (user ID, credentials, database connections) with `Depends()`; such parameters are automatically excluded from the tool schema. See the Custom Dependencies documentation for dependency injection details.

```python
from fastmcp import FastMCP
from fastmcp.dependencies import Depends

mcp = FastMCP()

def get_user_id() -> str:
    return "user_123"  # Injected at runtime

@mcp.tool
def get_user_details(user_id: str = Depends(get_user_id)) -> str:
    # user_id is injected by the server, not provided by the LLM
    return f"Details for {user_id}"
```
