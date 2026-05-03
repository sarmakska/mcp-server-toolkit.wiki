# Quick Start

```bash
git clone https://github.com/sarmakska/mcp-server-toolkit.git
cd mcp-server-toolkit
uv sync
cp .env.example .env
uv run mcp-toolkit run --transport stdio
```

## Connect from Claude Desktop

In `~/Library/Application Support/Claude/claude_desktop_config.json`:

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

Restart Claude Desktop. The bundled tools (filesystem, sarmalink) will appear.

## Connect from Cursor

`~/.cursor/mcp.json`:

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

## HTTP mode (remote)

```bash
uv run mcp-toolkit run --transport http --port 8000
curl http://localhost:8000/tools
```

Front it with Caddy or your platform's TLS termination for production use.
