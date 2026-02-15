# Secrets Management

> Homelab 2.0 Centralized Secrets Strategy

## Overview

All secrets managed centrally in a single `.env` file:
- **Location**: `/homelab/.env`
- **Git-ignored**: Never commit secrets
- **Template**: `.env.example` committed for reference

## Directory Structure

```
/homelab/
├── .env                    # Secrets (git-ignored)
├── .env.example            # Template (committed)
├── stacks/
│   ├── core/
│   │   └── docker-compose.yml
│   ├── ai-core/
│   │   └── docker-compose.yml
│   └── ...
└── scripts/
    └── deploy.sh
```

## Central .env Template

```bash
# =============================================================================
# HOMELAB 2.0 - CENTRAL SECRETS
# =============================================================================
# This file contains all secrets for Homelab 2.0
# Copy this to .env and fill in the values
# NEVER commit this file to git!

# =============================================================================
# CORE
# =============================================================================

# Timezone
TZ=America/New_York

# PostgreSQL (Unified Database)
POSTGRES_PASSWORD=changeme_generate_secure_random
POSTGRES_USER=homelab
POSTGRES_DB=homelab

# =============================================================================
# REVERSE PROXY
# =============================================================================

# Traefik
TRAEFIK_CLOUDFLARE_API_TOKEN=changeme
TRAEFIK_DASHBOARD_AUTH=admin:changeme_hash

# =============================================================================
# VAULTWARDEN
# =============================================================================

VAULTWARDEN_ADMIN_TOKEN=changeme_generate_secure_random
VAULTWARDEN_SIGNUPS_ALLOWED=false

# =============================================================================
# NFTY
# =============================================================================
NTFY_AUTH_TOKEN=changeme
NTFY_BASE_URL=https://ntfy.justinglittle.com

# =============================================================================
# GITEA
# =============================================================================
GITEA_ROOT_URL=http://gitea.justinglittle.com
GITEA_INTERNAL_URL=http://gitea:3000
GITEA_DB_PASSWORD=changeme
GITEA_SECRET_KEY=changeme_generate_secure_random
GITEA_ACCESS_TOKEN=changeme_create_in_gitea_ui

# =============================================================================
# N8N
# =============================================================================
N8N_HOST=n8n.justinglittle.com
N8N_PORT=5678
N8N_PROTOCOL=https
N8N_DB_PASSWORD=changeme
N8N_ENCRYPTION_KEY=changeme_generate_secure_random
N8N_WEBHOOK_URL://n8n.justinglittle.com=https/

# =============================================================================
# OPENWEBUI
# =============================================================================
OPENWEBUI_DB_PASSWORD=changeme
OPENWEBUI_ADMIN_EMAIL=admin@justinglittle.com
OPENWEBUI_ADMIN_PASSWORD=changeme

# =============================================================================
# OLLAMA
# =============================================================================
OLLAMA_HOST=0.0.0.0:11434
OLLAMA_MODELS=/mnt/volumes/ollama/models

# =============================================================================
# SUPABASE
# =============================================================================
SUPABASE_POSTGRES_PASSWORD=changeme
SUPABASE_JWT_SECRET=changeme_generate_secure_random
SUPABASE_ANON_KEY=changeme
SUPABASE_SERVICE_ROLE_KEY=changeme

# =============================================================================
# COMFYUI
# =============================================================================
COMFYUI_PASSWORD=changeme
COMFYUI_MODELS=/mnt/volumes/comfyui/models

# =============================================================================
# JEFF (SECOND BRAIN)
# =============================================================================
JEFF_SECRET_KEY=changeme_generate_secure_random
JEFF_DATABASE_URL=postgres://homelab:${POSTGRES_PASSWORD}@postgres:5432/jeff

# =============================================================================
# MCP SERVERS
# =============================================================================
GITEA_MCP_TOKEN=${GITEA_ACCESS_TOKEN}
N8N_MCP_TOKEN=${N8N_ENCRYPTION_KEY}
DOCLING_MCP_TOKEN=changeme
SUPABASE_MCP_TOKEN=${SUPABASE_SERVICE_ROLE_KEY}

# =============================================================================
# SILVERBULLET
# =============================================================================
SILVERBULLET_DATA=/mnt/volumes/silverbullet/data
SILVERBULLET_PLUGINS=github,s3

# =============================================================================
# DOCKHAND
# =============================================================================
DOCKHAND_GITEA_TOKEN=${GITEA_ACCESS_TOKEN}
DOCKHAND_WEBHOOK_SECRET=changeme
```

## Generating Secure Secrets

```bash
# Generate a secure random string
openssl rand -base64 32

# Or with /dev/urandom
head -c 32 /dev/urandom | base64
```

## Docker Compose Usage

### Option 1: env_file (Recommended)

```yaml
services:
  gitea:
    image: gitea/gitea:latest
    env_file:
      - /homelab/.env
    environment:
      - GITEA__database__HOST=postgres:5432
```

### Option 2: Docker Compose .env

```bash
# In each stack directory, create a symlink or copy
# Not recommended - leads to sprawl
```

## Stack .env Structure

Each stack's docker-compose.yml references the central .env:

```yaml
# stacks/core/docker-compose.yml
services:
  postgres:
    env_file:
      - ../../.env
    environment:
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_USER=${POSTGRES_USER}
```

## Secrets Rotation

### Manual Rotation

1. Update `.env` with new secrets
2. Restart affected containers:
   ```bash
   cd /homelab/stacks/core
   docker compose restart
   ```

### Automated (Future)

N8N workflow to rotate secrets:
1. Generate new secret
2. Update Vaultwarden
3. Update .env
4. Restart containers
5. Document in Gitea

## Migration from 1.0

1. **Audit existing secrets**:
   ```bash
   # Find all .env files
   find /mnt/volumes/docker-volumes -name ".env" -o -name ".env.*"
   ```

2. **Consolidate** into central `/homelab/.env`

3. **Update compose files** to use env_file

4. **Remove** old .env files

## Git Ignore

Ensure `.env` is git-ignored:

```gitignore
# .gitignore (in /homelab/)
.env
.env.local
.env.*.local
*.log
```

---

*Last Updated: 2026-02-15*
