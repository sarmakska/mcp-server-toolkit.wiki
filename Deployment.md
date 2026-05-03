# Deployment

## Docker (recommended)

```bash
docker build -t mcp-toolkit .
docker run -p 8000:8000 --env-file .env mcp-toolkit
```

Image is `python:3.12-slim` based, around 180MB.

## Fly.io

```bash
fly launch
fly secrets set MCP_AUTH=api_key MCP_API_KEY=$(openssl rand -hex 32) MCP_SARMALINK_API_KEY=...
fly deploy
```

Fly handles HTTPS, load balancing, and global edge.

## Kubernetes

Helm chart not included in v1.0.0. For now, a simple Deployment + Service + Ingress works:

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
          image: ghcr.io/your-org/mcp-toolkit:1.0.0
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
```

## VPS

Hetzner CCX13 (€13/month, 2 vCPU, 8GB) handles this comfortably. Use Caddy for HTTPS:

```
mcp.your-domain.com {
  reverse_proxy localhost:8000
}
```

## Local stdio (no deployment needed)

Run via `uv run mcp-toolkit run --transport stdio` and have your client (Claude Desktop, Cursor) launch it as a subprocess. No HTTP, no auth, no cloud.
