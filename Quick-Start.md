# Quick Start

```bash
git clone https://github.com/sarmakska/mcp-server-toolkit.git
cd mcp-server-toolkit
uv sync
cp .env.example .env
uv run mcp-toolkit run --transport stdio
```

That boots an MCP server over stdio with the bundled filesystem and sarmalink plugins registered. Check the configuration any time with:

```bash
uv run mcp-toolkit doctor
```

## Drive it by hand

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | uv run mcp-toolkit run --transport stdio
```

The first line negotiates the protocol version and returns `serverInfo`; the second lists the registered tools with their input and output schemas. A runnable client is in `examples/mcp_client.py`:

```bash
uv run python examples/mcp_client.py
```

## Connect from a desktop client

Add an entry to your client's MCP server configuration that launches the server over stdio:

```json
{
  "mcpServers": {
    "sarma-toolkit": {
      "command": "uv",
      "args": ["--directory", "/path/to/mcp-server-toolkit", "run", "mcp-toolkit", "run", "--transport", "stdio"]
    }
  }
}
```

Restart the client. The bundled tools (`read_file`, `write_file`, `list_files`, `ai_chat`, `summarise`, `classify`) will appear. The filesystem plugin sandboxes everything under `MCP_FS_ROOT` (default `~/mcp-data`).

## HTTP mode (remote)

```bash
uv run mcp-toolkit run --transport http --port 8000

# MCP JSON-RPC endpoint
curl -s localhost:8000/mcp -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# JSON-RPC 2.0 batch: an array in, an array out (notifications omitted)
curl -s localhost:8000/mcp -d '[
  {"jsonrpc":"2.0","id":1,"method":"ping"},
  {"jsonrpc":"2.0","id":2,"method":"tools/list"}
]'

# REST convenience surface
curl -s localhost:8000/tools
curl -s localhost:8000/health
```

Batches also work over stdio: put the whole array on a single line. Note that MCP revision `2025-06-18` dropped batching, so use it with clients negotiating `2025-03-26` or `2024-11-05`.

Turn on auth before exposing it. See [Auth-Modes](Auth-Modes). Front it with TLS termination from your platform or Caddy for production use; see [Deployment](Deployment).
