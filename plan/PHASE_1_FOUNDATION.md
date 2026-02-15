# Phase 1: Foundation

> Deploy core infrastructure: Traefik, Postgres, Vaultwarden, ntfy

## Goal

Set up the foundational infrastructure that all other services depend on:
- Reverse proxy (Traefik)
- Unified database (Postgres)
- Secrets management (Vaultwarden)
- Notifications (ntfy)

## Prerequisites

- [ ] Phase 0 Complete (Gitea running with MCP)
- [ ] Domain configured in Cloudflare
- [ ] NAS volumes mounted and accessible

## Tasks

### 1.1 Deploy Traefik

```yaml
# stacks/core/traefik/docker-compose.yml
services:
  traefik:
    image: traefik:v3.0
    container_name: traefik
    restart: always
    networks:
      - homelab_core
    ports:
      - "80:80"
      - "443:443"
      - "127.0.0.1:8080:8080"  # Dashboard (local only)
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /mnt/volumes/traefik/acme.json:/acme.json
      - /mnt/volumes/traefik/config:/etc/traefik:ro
    environment:
      - CF_API_EMAIL=${CF_API_EMAIL}
      - CF_API_KEY=${CF_API_TOKEN}
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dashboard.rule=Host(`traefik.justinglittle.com`)"
      - "traefik.http.routers.dashboard.service=api@internal"

networks:
  homelab_core:
    name: homelab_core
    driver: bridge
```

**Traefik config (`/mnt/volumes/traefik/config/traefik.yml`):**
```yaml
api:
  dashboard: true
  insecure: true

entryPoints:
  web:
    address: ":80"
  websecure:
    address: ":443"

providers:
  docker:
    endpoint: "unix:///var/run/docker.sock"
    exposedByDefault: false
    network: homelab_core

certificatesResolvers:
  cloudflare:
    acme:
      email: your-email@justinglittle.com
      storage: /acme.json
      dnsChallenge:
        provider: cloudflare
```

### 1.2 Deploy Unified Postgres

```yaml
# stacks/core/postgres/docker-compose.yml
services:
  postgres:
    image: postgres:16
    container_name: postgres
    restart: always
    networks:
      - homelab_core
    environment:
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_DB=${POSTGRES_DB}
    volumes:
      - /mnt/volumes/postgres/data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

networks:
  homelab_core:
    name: homelab_core
    external: true
```

**Initial databases to create:**
```sql
CREATE DATABASE gitea;
CREATE DATABASE n8n;
CREATE DATABASE openwebui;
CREATE DATABASE jeff;
-- Supabase keeps its own Postgres
```

### 1.3 Deploy Vaultwarden

```yaml
# stacks/core/vaultwarden/docker-compose.yml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: always
    networks:
      - homelab_core
    volumes:
      - /mnt/volumes/vaultwarden/data:/data
    environment:
      - SIGNUPS_ALLOWED=false
      - ADMIN_TOKEN=${VAULTWARDEN_ADMIN_TOKEN}
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.vault.rule=Host(`vault.justinglittle.com`)"
      - "traefik.http.routers.vault.entrypoints=websecure"
      - "traefik.http.routers.vault.tls.certresolver=cloudflare"
      - "traefik.http.services.vault.loadbalancer.server.port=80"
```

### 1.4 Deploy ntfy

```yaml
# stacks/core/ntfy/docker-compose.yml
services:
  ntfy:
    image: binwiederhier/ntfy:latest
    container_name: ntfy
    restart: always
    networks:
      - homelab_core
    volumes:
      - /mnt/volumes/ntfy/data:/data
    environment:
      - NTFY_AUTH_FILE=/data/auth.db
      - NTFY_BASIC_AUTH_USER=admin
      - NTFY_BASIC_AUTH_PASS=${NTFY_AUTH_PASSWORD}
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.ntfy.rule=Host(`ntfy.justinglittle.com`)"
      - "traefik.http.routers.ntfy.entrypoints=websecure"
      - "traefik.http.routers.ntfy.tls.certresolver=cloudflare"
      - "traefik.http.services.ntfy.loadbalancer.server.port=80"
```

### 1.5 Create Central .env

Create `/homelab/.env` with all secrets from `SECRETS.md` template.

### 1.6 Configure Cloudflare Tunnel

```bash
# Tunnel configuration (cloudflared)
# Point to Traefik, not individual services

# tunnel.yaml
ingress:
  - hostname: jeff.justinglittle.com
    service: http://traefik:80
  - hostname: gitea.justinglittle.com
    service: http://traefik:80
  - hostname: n8n.justinglittle.com
    service: http://traefik:80
  - hostname: ai.justinglittle.com
    service: http://traefik:80
  - hostname: ntfy.justinglittle.com
    service: http://traefik:80
  - hostname: vault.justinglittle.com
    service: http://traefik:80
  - service: http_status:404
```

## Validation Checklist

- [ ] Traefik accessible at `traefik.justinglittle.com`
- [ ] Postgres accepting connections
- [ ] Vaultwarden accessible at `vault.justinglittle.com`
- [ ] ntfy accessible at `ntfy.justinglittle.com`
- [ ] All services accessible via Cloudflare Tunnel
- [ ] SSL certificates auto-generated

## Post-Phase 1 Checklist

- [ ] Traefik routing working
- [ ] Unified Postgres running
- [ ] Vaultwarden configured with admin user
- [ ] ntfy working (test with curl)
- [ ] Central .env created
- [ ] Docs updated in Gitea

---

*Last Updated: 2026-02-15*
