# mcp-server-toolkit

Production-ready Model Context Protocol server starter with auth, tracing, and a plugin system.

Built by [Sarma Linux](https://sarmalinux.com). MIT licence.

---

## What this is

MCP became the default integration layer for agents in late 2025. Every serious agent now speaks it. Most reference servers are toys: a single tool, no auth, no observability.

This toolkit is the opinionated batteries-included alternative. Scaffold an MCP server in one command. Drop tool handlers into a plugins directory. Get OAuth 2.1 with PKCE, structured logging, OpenTelemetry traces, rate limiting, and a typed tool registry for free. Runs over stdio for local agents and streamable HTTP for remote ones — same code path.

## Who this is for

- Engineers wiring tools into desktop agents (Cursor, Claude Desktop, other MCP clients).
- Teams building remote MCP servers that need auth and observability from day one.
- Anyone who does not want to write the plumbing for auth, transport, and tracing themselves.

## Key features

- **Two transports** — stdio for local clients, streamable HTTP for remote deployment.
- **OAuth 2.1 + PKCE** or API key auth, configurable per env var.
- **Plugin system** — one Python file, one decorator, auto-imported on start.
- **OpenTelemetry traces** exported to any OTLP collector.
- **Rate limiting** per client, configurable.
- **Distroless Docker image** ~120MB, runs on Fly.io / Render / Railway / k8s.

## Stack

Python 3.12, uv, FastAPI 0.115, MCP SDK 1.4, OpenTelemetry.

---

## How it fits together

```mermaid
graph TD
  Client[MCP Client<br/>Desktop / Cursor / IDE]
  Client -->|stdio JSON-RPC| Stdio[stdio transport]
  Client -->|streamable HTTP| HTTP[FastAPI HTTP transport]
  Stdio --> Reg[Tool Registry]
  HTTP --> Auth[OAuth 2.1 / API key]
  Auth --> Reg
  Reg --> P1[plugin: filesystem]
  Reg --> P2[plugin: sarmalink]
  P2 -->|api.sarmalink.ai| SLAI[SarmaLink-AI]
```

A single `serve()` call selects the transport from settings, wires telemetry, and imports the plugin packages. Importing a plugin runs its `@registry.tool` decorators, which is the only registration step. Both transports share one registry, so a tool written once is reachable over stdio for a local agent and over HTTP for a remote one with no code change.

The registry derives a minimal JSON schema from each handler signature: every parameter becomes a string property and parameters without a default become required. The stdio transport speaks JSON-RPC 2.0 (`tools/list`, `tools/call`); the HTTP transport exposes `/health`, `/tools`, and `POST /tools/{name}`. Telemetry is opt-in: set an OTLP endpoint and every tool call is exported as a span, otherwise structlog still emits structured JSON logs.

## Real-world use cases

- **Internal tool gateway.** Run one HTTP instance behind your reverse proxy, register filesystem, database, and ticketing tools as plugins, and point every agent in the organisation at it. Auth and rate limiting are enforced centrally rather than re-implemented per client.
- **Local developer agent.** Run over stdio from Claude Desktop or Cursor with `MCP_AUTH=none`. The same plugin code that serves production over HTTP works locally with zero changes, so behaviour is identical between environments.
- **AI provider bridge.** The bundled sarmalink plugin shows the pattern for wrapping any external API as MCP tools, with the API key supplied by environment variable and the call traced end to end.

---

## Troubleshooting

**`uv sync` fails to resolve or build.** The project declares its wheel package explicitly, so a clean `uv sync --dev` should resolve all 70-odd packages. If you see a stale environment warning about `VIRTUAL_ENV`, it is harmless: uv targets the project `.venv`, not whatever shell you activated. Pass `--active` only if you deliberately want the active environment.

**No tools show up in `tools/list`.** Tools register as a side effect of importing the plugin package, so a plugin only appears if its package is imported on start. Confirm the plugin lives under `src/mcp_toolkit/plugins/<name>/handlers.py` and that the handlers module is imported. Run `uv run mcp-toolkit doctor` to print the number of registered tools.

**HTTP transport returns 401 or 403.** Auth is controlled by `MCP_AUTH`. With `MCP_AUTH=none` every request passes; with `api_key` or `oauth` you must present a valid credential. For local development over stdio, set `MCP_AUTH=none`. Check that the env prefix is correct: every setting uses the `MCP_` prefix, so it is `MCP_AUTH`, not `AUTH`.

**No traces in my collector.** Telemetry is opt-in. Set `MCP_OTEL_ENDPOINT` to your OTLP collector URL; if it is unset, the server still emits structured JSON logs via structlog but exports no spans. Verify the endpoint is reachable from the container, not just from your host.

**The sarmalink plugin reports it is not configured.** Set `MCP_SARMALINK_API_KEY`. Running `uv run mcp-toolkit doctor` reports whether SarmaLink is configured.

## Wiki pages

- [Architecture](Architecture) — transport diagram, tool registration flow, transport selection
- [Quick-Start](Quick-Start) — install, stdio and HTTP modes, Claude Desktop and Cursor integration
- [Plugin-Authoring](Plugin-Authoring) — minimum plugin, side-effect tools, returning rich data, error handling
- [Auth-Modes](Auth-Modes) — API key vs OAuth 2.1, configuration
- [Observability](Observability) — OpenTelemetry setup, structlog, what to monitor
- [Deployment](Deployment) — Docker, Fly.io, Render, behind a reverse proxy
- [Roadmap](Roadmap) — what is shipped and what is next

## Repository

[github.com/sarmakska/mcp-server-toolkit](https://github.com/sarmakska/mcp-server-toolkit)
