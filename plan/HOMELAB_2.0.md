# Homelab 2.0 - Master Plan

> AI Second Brain with full MCP integration, self-documenting capabilities

## Overview

A self-hosted, Docker-based AI Second Brain homelab with:
- **Self-hosted**: As much as possible
- **Ephemeral**: Data/configs on NAS
- **FOSS**: Open source preferred
- **MCP-first**: Interoperable via MCP
- **Self-documenting**: Auto-updates docs from environment

---

## Domain Configuration

| Service | URL | Purpose |
|---------|-----|---------|
| Jeff | `jeff.justinglittle.com` | Second Brain Dashboard |
| Gitea | `gitea.justinglittle.com` | Git, Configs, Docs |
| N8N | `n8n.justinglittle.com` | Automation |
| AI Chat | `ai.justinglittle.com` | OpenWebUI |
| Docs | `docs.justinglittle.com` | Silverbullet (Markdown editor) |
| ntfy | `ntfy.justinglittle.com` | Notifications |
| Vault | `vault.justinglittle.com` | Secrets |
| Traefik | `*.justinglittle.com` | Reverse Proxy |

---

## Database Architecture

| Database | Purpose | Connection |
|----------|---------|------------|
| **Postgres** (unified) | Gitea, N8N, OpenWebUI | `postgres:5432` |
| **Supabase** (rebuild + migrate) | RAG pipelines, vectors | Existing → New |

---

## Services by Stack

### Stack: core
| Service | Port | Purpose |
|---------|------|---------|
| Traefik | 80, 443 | Reverse proxy, SSL |
| Postgres | 5432 | Unified database |
| Vaultwarden | 80 | Secrets management |
| Docker Socket Proxy | 2375 | Secure Docker access |
| ntfy | 80 | Notifications |

### Stack: ai-core
| Service | Port | Purpose |
|---------|------|---------|
| Ollama | 11434 | Local LLM |
| OpenWebUI | 8080 | AI Chat UI |
| MCPO | 3001 | MCP proxy for Ollama |

### Stack: dev
| Service | Port | Purpose |
|---------|------|---------|
| Gitea | 3000 | Git repos, wiki, issues |
| Gitea MCP | 5001 | MCP server for Gitea |
| OpenCode | 3000 | AI coding assistant |

### Stack: automation
| Service | Port | Purpose |
|---------|------|---------|
| N8N | 5678 | Workflow automation |
| N8N MCP | 5002 | MCP server for N8N |
| Docling | 3002 | Document parsing |
| Docling MCP | 5003 | MCP server for Doc: mcp-gling |

### Stackateway
| Service | Port | Purpose |
|---------|------|---------|
| ContextForge | 3100 | Unified MCP gateway |
| Supabase MCP | 5004 | MCP server for Supabase |

### Stack: media
| Service | Port | Purpose |
|---------|------|---------|
| ComfyUI | 8188 | AI image generation |
| ComfyOL | 3003 | Lightweight image API |
| Presenton | 3004 | Presentation tool |

### Stack: docs
| Service | Port | Purpose |
|---------|------|---------|
| Silverbullet | 3030 | Markdown editor |

---

## Jeff (Second Brain) Architecture

**URL**: `jeff.justinglittle.com`

```
Jeff (SvelteKit)
├── /                   - Dashboard (links, metrics, todos)
├── /chat               - Hybrid: OpenWebUI embed + custom lightweight
├── /docs               - Markdown viewer (from Gitea Wiki)
├── /rag                - RAG pipeline status (Supabase)
├── /n8n                - Workflow stats, trigger links
├── /image              - Image generation (ComfyUI/ComfyOL)
├── /todos              - Custom kanban/todos
├── /alerts             - ntfy message feed
└── /admin              - Container health, system metrics
```

---

## Backup Strategy

### n8n Workflows (Hybrid)
1. **Git-based (daily)**: N8N exports each workflow as JSON → commits to `homelab-backups/workflows/`
2. **Binary (weekly)**: n8n native `.tar.gz` → NAS

### Databases
- Postgres: Daily `pg_dump` → NAS
- Supabase: Daily backup → NAS

### Containers
- Volume snapshots via Proxmox (existing)

---

## Implementation Phases

### Phase 0: Gitea First (Week 1) ⚡️
**Goal**: Set up Gitea with MCP so OpenCode can access docs/configs

- [ ] Fix Gitea MCP (wrong env vars)
- [ ] Configure Gitea with correct MCP environment variables
- [ ] Verify MCP accessible to OpenCode
- [ ] Create repo: `homelab-config` (docker-compose files)
- [ ] Create repo: `homelab-docs` (documentation)

### Phase 1: Foundation (Week 2)
- [ ] Deploy Traefik with Cloudflare integration
- [ ] Set up unified Postgres
- [ ] Create central `.env` structure
- [ ] Define port/domain allocation
- [ ] Deploy Vaultwarden
- [ ] Deploy ntfy

### Phase 2: Core Services Migration (Week 3)
- [ ] Migrate Gitea → unified Postgres
- [ ] Migrate N8N → unified Postgres
- [ ] Migrate OpenWebUI → unified Postgres
- [ ] Configure Dockhand with `homelab-config` repo

### Phase 3: Stack Reorganization (Week 4)
- [ ] Deploy Ollama + OpenWebUI + MCPO
- [ ] Deploy N8N + N8N MCP + Docling
- [ ] Deploy ContextForge (all MCPs)
- [ ] Deploy Supabase (rebuild, migrate data)
- [ ] Deploy Silverbullet

### Phase 4: Media Stack (Week 5)
- [ ] Deploy ComfyUI
- [ ] Deploy ComfyOL
- [ ] Configure N8N webhooks for image generation
- [ ] Test invoke from OpenWebUI

### Phase 5: Self-Documenting (Week 6)
- [ ] N8N health-check workflow → ntfy
- [ ] Auto-docs to Gitea Wiki (container status, architecture)
- [ ] Service discovery workflow (what's running)
- [ ] Config auditor (scan for hardcoded secrets)

### Phase 6: Jeff (Week 7+)
- [ ] Deploy SvelteKit container
- [ ] Dashboard: links, metrics, todos
- [ ] Chat: hybrid OpenWebUI + custom
- [ ] RAG status from Supabase
- [ ] n8n stats integration
- [ ] ntfy alert feed
- [ ] Image generation panel

---

## Self-Healing / Self-Documenting Workflow

```
                    ┌─────────────────┐
                    │ homelab-config  │
                    │    (Gitea)      │
                    └────────┬────────┘
                             │ push
                    ┌────────▼────────┐
                    │    Dockhand     │
                    │  (deploys)      │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
      ┌───────────┐  ┌───────────┐  ┌───────────┐
      │   AI Stack │  │  Dev Stack│  │  Auto     │
      └───────────┘  └───────────┘  └───────────┘
              │              │              │
              └──────────────┼──────────────┘
                             ▼
                    ┌─────────────────┐
                    │      N8N        │
                    │  (monitors)     │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │  ntfy    │  │  Gitea   │  │  Jeff     │
        │ (alerts) │  │  (wiki)  │  │(dashboard)│
        └──────────┘  └──────────┘  └──────────┘
```

---

## Networking Map

| Service | Internal | External URL | Note |
|---------|----------|--------------|------|
| Traefik | 80, 443 | `*.justinglittle.com` | Reverse proxy |
| Gitea | 3000 | gitea.justinglittle.com | Git + Docs |
| N8N | 5678 | n8n.justinglittle.com | Automation |
| OpenWebUI | 8080 | ai.justinglittle.com | AI Chat |
| Jeff | 3000 | jeff.justinglittle.com | Dashboard |
| Silverbullet | 3030 | docs.justinglittle.com | Markdown |
| ntfy | 80 | ntfy.justinglittle.com | Notifications |
| Vaultwarden | 80 | vault.justinglittle.com | Secrets |
| Postgres | 5432 | (internal) | Database |
| Ollama | 11434 | (internal) | LLM |
| ComfyUI | 8188 | (internal) | Image Gen |
| ContextForge | 3100 | (internal) | MCP Gateway |

---

## Port Allocation

| Range | Purpose |
|-------|---------|
| 80, 443 | Traefik (HTTP/HTTPS) |
| 3000-3999 | User-facing web apps |
| 5000-5999 | MCP servers |
| 7000-7999 | Databases |
| 8000-8999 | Heavy workloads (ComfyUI) |
| 9000-9999 | Dev tools / monitoring |

---

## Secrets Management - .env Structure

```bash
# Core
POSTGRES_PASSWORD=<secure-random>
TZ=America/New_York

# Services (prefixed)
OLLAMA_HOST=0.0.0.0:11434

# Gitea
GITEA__DATABASE__TYPE=postgres
GITEA__DATABASE__HOST=postgres:5432
GITEA__DATABASE__NAME=gitea
GITEA__DATABASE__USER=gitea
GITEA__DATABASE__PASSWD=${GITEA_DB_PASSWORD}

# N8N
N8N_DB_TYPE=postgresdb
N8N_DB_POSTGRESDB_HOST=postgres
N8N_DB_POSTGRESDB_PORT=5432
N8N_DB_POSTGRESDB_DATABASE=n8n
N8N_DB_POSTGRESDB_USER=n8n
N8N_DB_POSTGRESDB_PASSWORD=${N8N_DB_PASSWORD}

# OpenWebUI
OPENWEBUI_DB_URL=postgres://openwebui:${OPENWEBUI_DB_PASSWORD}@postgres:5432/openwebui
```

---

## Phase Dependencies

```
Phase 0 (Gitea First)
  └── Gitea → needs: Postgres

Phase 1 (Foundation)
  ├── Traefik → needs: Docker
  ├── Postgres → needs: volume
  ├── Vaultwarden → needs: Postgres
  └── ntfy → needs: volume

Phase 2 (Migration)
  ├── Gitea → needs: Postgres (migrate)
  ├── N8N → needs: Postgres (migrate)
  └── OpenWebUI → needs: Postgres (migrate)

Phase 3 (Reorg)
  ├── Ollama → needs: GPU (optional)
  ├── OpenWebUI → needs: Ollama
  ├── Docling → needs: volume
  └── Supabase → needs: volume (migrate)

Phase 4 (Media)
  ├── ComfyUI → needs: GPU (optional), volume
  └── ComfyOL → needs: volume

Phase 5 (Self-Doc)
  └── N8N workflows → needs: N8N, ntfy, Gitea

Phase 6 (Jeff)
  └── Jeff → needs: Gitea, N8N, Supabase, ntfy, Ollama
```

---

## Next Steps

1. ✅ Save this plan to `homelab-docs/plan/`
2. ⏳ Fix Gitea MCP (Phase 0)
3. ⏳ Connect OpenCode to Gitea MCP
4. ⏳ Create initial repos in Gitea

---

*Last Updated: 2026-02-15*
*Document Version: 1.0*
