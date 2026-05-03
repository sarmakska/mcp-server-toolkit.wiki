# Plugin Authoring

A plugin is a Python module that registers tool handlers via `@registry.tool`. Drop it in `src/mcp_toolkit/plugins/<name>/handlers.py` and add an `__init__.py` that imports `handlers`.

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

That is enough. The plugin is auto-imported by `server.py` on start.

## Tools with side effects

```python
@registry.tool("create_invoice", description="Create a Stripe invoice")
async def create_invoice(customer_email: str, amount_pence: int, currency: str = "GBP") -> dict:
    # Real code: call Stripe API
    return {"id": "in_...", "hosted_invoice_url": "..."}
```

Required vs optional parameters: optional ones have defaults. The schema reflects this automatically.

## Returning rich data

Return a dict with a `text` field for human-readable, plus any structured data the agent might use:

```python
@registry.tool("get_weather", description="Current weather for a city")
async def get_weather(city: str) -> dict:
    return {
        "text": f"Currently 14°C, partly cloudy in {city}",
        "city": city,
        "temperature_c": 14,
        "conditions": "partly cloudy",
    }
```

## Errors

Raise. The transport translates exceptions to MCP error responses. Be specific:

```python
@registry.tool("read_secret_file")
async def read_secret_file(path: str) -> str:
    if not is_permitted(path):
        raise PermissionError(f"Access denied: {path}")
    return open(path).read()
```

## Async always

Every handler is `async`. Use `httpx.AsyncClient`, not `requests`. Use `asyncpg` or `aiosqlite`, not `psycopg2` or `sqlite3` in blocking mode. If you must call blocking code, wrap it in `loop.run_in_executor`.
