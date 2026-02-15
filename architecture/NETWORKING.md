# Networking & Port Allocation

> Homelab 2.0 Networking Strategy

## Architecture Overview

```
                    ┌─────────────────────────────────────┐
                    │         Cloudflare Tunnel          │
                    │    (External → Internal)           │
                    └──────────────┬──────────────────────┘
                                   │
                    ┌──────────────▼──────────────────────┐
                    │           Traefik                   │
                    │     (Reverse Proxy / SSL)           │
                    │     *.justinglittle.com             │
                    └──────────────┬──────────────────────┘
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         │                         │                         │
         ▼                         ▼                         ▼
┌────────────────┐      ┌────────────────┐      ┌────────────────┐
│   ai-core      │      │   dev          │      │  automation    │
│   Network      │      │   Network      │      │  Network       │
└────────────────┘      └────────────────┘      └────────────────┘
```

## External URLs (Traefik)

| Service | URL | Internal Port | Stack |
|---------|-----|---------------|-------|
| Jeff | `jeff.justinglittle.com` | 3000 | web |
| Gitea | `gitea.justinglittle.com` | 3000 | dev |
| N8N | `n8n.justinglittle.com` | 5678 | automation |
| OpenWebUI | `ai.justinglittle.com` | 8080 | ai-core |
| Silverbullet | `docs.justinglittle.com` | 3030 | docs |
| ntfy | `ntfy.justinglittle.com` | 80 | core |
| Vaultwarden | `vault.justinglittle.com` | 80 | core |

## Internal Services (No External URL)

| Service | Internal Port | Purpose |
|---------|---------------|---------|
| Postgres | 5432 | Unified database |
| Ollama | 11434 | Local LLM |
| ComfyUI | 8188 | Image generation |
| ContextForge | 3100 | MCP Gateway |
| Docker Socket | 2375 | Docker API |
| Supabase | 5432/80 | Vector/RAG DB |

## MCP Servers

| MCP Server | Internal Port | Stack |
|------------|---------------|-------|
| Gitea MCP | 3006 / 5001 | dev |
| N8N MCP | 5002 | automation |
| Docling MCP | 5003 | automation |
| Supabase MCP | 5004 | mcp-gateway |

## Port Allocation Ranges

| Range | Purpose | Example |
|-------|---------|---------|
| 80, 443 | Traefik (HTTP/HTTPS) | - |
| 3000-3099 | User-facing web apps | Gitea, Jeff, Silverbullet |
| 3100-3199 | MCP / API gateways | ContextForge |
| 5000-5999 | MCP servers | Gitea MCP, N8N MCP |
| 5678 | N8N | - |
| 7000-7999 | Databases | Postgres |
| 8000-8999 | Heavy workloads | ComfyUI |
| 9000-9999 | Dev tools | OpenCode |
| 11434 | Ollama | - |

## Docker Networks

### Core Network
- Traefik
- Vaultwarden
- ntfy
- Postgres
- Docker Socket Proxy

### Stack Networks
Each stack gets its own Docker network for isolation:

```
network: homelab_ai-core
  - ollama
  - openwebui
  - mcpo

network: homelab_dev
  - gitea
  - gitea-mcp
  - opencode

network: homelab_automation
  - n8n
  - n8n-mcp
  - docling
  - docling-mcp
```

## Traefik Configuration

### Labels for Dynamic Routing

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.gitea.rule=Host(`gitea.justinglittle.com`)"
  - "traefik.http.routers.gitea.entrypoints=websecure"
  - "traefik.http.routers.gitea.tls.certresolver=cloudflare"
  - "traefik.http.services.gitea.loadbalancer.server.port=3000"
```

### Cloudflare Integration

- Use Cloudflare Tunnel for external access
- Traefik handles internal routing
- SSL terminated at Cloudflare or Traefik (configurable)

## Firewall Rules (if applicable)

```
# Allow incoming
- 80/tcp   (HTTP)
- 443/tcp  (HTTPS)

# Internal only (no external)
- 5432/tcp (Postgres)
- 11434/tcp (Ollama)
- 2375/tcp (Docker)
```

## Migration Notes

### Current → Target Port Mapping

| Service | Current Port | Target Port | Notes |
|---------|---------------|--------------|-------|
| Gitea | 3005 | 3000 | Standardize |
| Gitea MCP | (not working) | 3006 | New |
| N8N | 5678 | 5678 | Keep |
| OpenWebUI | 8080 | 8080 | Keep |
| Postgres | 5432 | 5432 | Keep (unified) |
| Vaultwarden | - | 80 | New |
| ntfy | - | 80 | New |
| Traefik | - | 80, 443 | New |
| Jeff | - | 3000 | New |
| Silverbullet | - | 3030 | New |
| ContextForge | - | 3100 | New |

---

*Last Updated: 2026-02-15*
