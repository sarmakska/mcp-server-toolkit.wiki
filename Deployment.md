# Deployment

## Container image (recommended)

```bash
docker build -t mcp-toolkit .
docker run -p 8000:8000 --env-file .env mcp-toolkit
```

The image is a reproducible uv-based multi-stage build: dependencies are installed from `uv.lock` into a virtual environment, then copied into a `python:3.12-slim` runtime that runs as a non-root user. It starts the HTTP transport on port 8000 and ships a Docker `HEALTHCHECK` that probes `/health`. Always run with auth enabled when the port is reachable; see [Auth-Modes](Auth-Modes).

## Fly.io

```bash
fly launch
fly secrets set MCP_AUTH=api_key MCP_API_KEY=$(openssl rand -hex 32) MCP_SARMALINK_API_KEY=...
fly deploy
```

Fly handles HTTPS, load balancing, and global edge. Add `MCP_RATE_LIMIT_RPS` for public endpoints.

## Kubernetes

A Deployment plus Service and Ingress works. Use the built-in `/health` endpoint for probes:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mcp-toolkit
spec:
  replicas: 2
  selector:
    matchLabels:
      app: mcp-toolkit
  template:
    metadata:
      labels:
        app: mcp-toolkit
    spec:
      containers:
        - name: mcp-toolkit
          image: ghcr.io/your-org/mcp-toolkit:1.1.0
          ports:
            - containerPort: 8000
          env:
            - name: MCP_AUTH
              value: api_key
            - name: MCP_API_KEY
              valueFrom:
                secretKeyRef:
                  name: mcp-api-key
                  key: value
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
```

The in-process rate limiter is per-replica. For a shared limit across replicas, put a limiter in your ingress or wait for the planned Redis-backed limiter (see [Roadmap](Roadmap)).

## VPS behind Caddy

```
mcp.your-domain.com {
  reverse_proxy localhost:8000
}
```

Caddy terminates TLS; the toolkit handles auth and rate limiting.

## Local stdio (no deployment)

Run `uv run mcp-toolkit run --transport stdio` and have your client launch it as a subprocess. No HTTP, no auth, no cloud. See [Quick-Start](Quick-Start).
