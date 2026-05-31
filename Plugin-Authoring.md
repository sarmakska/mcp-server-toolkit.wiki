# Plugin Authoring

A plugin is a Python package that registers tool handlers with `@registry.tool`. Drop it in `src/mcp_toolkit/plugins/<name>/handlers.py`, add an `__init__.py` that imports `handlers`, and import the package in `server.py` so it registers on start. Run `mcp-toolkit init <name>` to print the scaffold.

## Minimum plugin

```python
# src/mcp_toolkit/plugins/myplugin/__init__.py
from . import handlers  # noqa: F401
```

```python
# src/mcp_toolkit/plugins/myplugin/handlers.py
from ...registry import registry

@registry.tool("greet", description="Say hello")
async def greet(name: str) -> str:
    return f"Hello, {name}"
```

Add `from .plugins import myplugin` to `load_plugins()` in `server.py` and it is live.

## Type hints drive the schema

The registry derives an input JSON Schema from the handler signature:

```python
@registry.tool("create_invoice", description="Create an invoice")
async def create_invoice(customer_email: str, amount_pence: int, currency: str = "GBP") -> dict:
    return {"id": "in_...", "hosted_invoice_url": "..."}
```

`customer_email` (str, no default) and `amount_pence` (int, no default) are required; `currency` is optional. The generated schema rejects unknown arguments because it sets `additionalProperties: false`. Supported mappings: `str`, `int`, `float`, `bool`, `list[X]`, `dict`, and `X | None` (treated as the inner type).

## Validating output

Pass an `output_schema` and the return value is validated on every call, then surfaced to the client as MCP `structuredContent`:

```python
@registry.tool(
    "get_weather",
    description="Current weather for a city",
    output_schema={
        "type": "object",
        "properties": {
            "city": {"type": "string"},
            "temperature_c": {"type": "number"},
            "conditions": {"type": "string"},
        },
        "required": ["city", "temperature_c", "conditions"],
    },
)
async def get_weather(city: str) -> dict:
    return {"city": city, "temperature_c": 14.0, "conditions": "partly cloudy"}
```

A full runnable version is in `examples/weather_plugin.py`.

## Errors

Raise. The protocol layer turns a validation failure into JSON-RPC `-32602` and any other handler exception into a tool result with `isError: true`, so the agent sees the message:

```python
@registry.tool("read_secret_file", description="Read a permitted file")
async def read_secret_file(path: str) -> str:
    if not is_permitted(path):
        raise PermissionError(f"Access denied: {path}")
    return open(path).read()
```

## Async always

Every handler is `async`; the decorator rejects a sync function at registration time. Use `httpx.AsyncClient`, not `requests`, and async database drivers. If you must call blocking code, wrap it in `loop.run_in_executor`. Log through structlog, never `print`, so stdout stays a clean JSON-RPC channel under the stdio transport.
