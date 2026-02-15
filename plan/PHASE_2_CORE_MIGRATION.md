# Phase 2: Core Services Migration

> Migrate existing services to unified Postgres and configure Dockhand

## Goal

Migrate Gitea, N8N, and OpenWebUI from their embedded/internal databases to the unified Postgres instance.

## Prerequisites

- [ ] Phase 1 Complete (Traefik, Postgres, Vaultwarden, ntfy running)
- [ ] Existing service data backed up

## Migration Strategy

### General Steps for Each Service

1. **Backup** existing data
2. **Stop** existing container
3. **Update** docker-compose to use unified Postgres
4. **Import** data (if migrating) or start fresh
5. **Start** new container
6. **Verify** functionality
7. **Update** Traefik labels

## 2.1 Migrate Gitea

### Backup Existing
```bash
# Backup current Gitea data
docker exec gitea-db pg_dump -U gitea gitea > gitea_backup_$(date +%Y%m%d).sql

# Backup files
rsync -av /mnt/volumes/docker-volumes/gitea/ /mnt/volumes/gitea_backup/
```

### Update Compose
```yaml
# stacks/dev/gitea/docker-compose.yml
services:
  gitea:
    image: gitea/gitea:latest
    container_name: gitea
    restart: always
    networks:
      - homelab_core
      - homelab_dev
    volumes:
      - /mnt/volumes/gitea/gitea/data:/var/lib/gitea
      - /mnt/volumes/gitea/gitea/config:/etc/gitea
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "3000:3000"
      - "2222:22"
    environment:
      - GITEA__database__DB_TYPE=postgres
      - GITEA__database__HOST=postgres:5432
      - GITEA__database__NAME=gitea
      - GITEA__database__USER=${POSTGRES_USER}
      - GITEA__database__PASSWD=${GITEA_DB_PASSWORD}
      - GITEA__server__ROOT_URL=https://gitea.justinglittle.com
      - GITEA__server__HTTP_PORT=3000
      - GITEA__server__SSH_PORT=2222
    env_file:
      - ../../.env
    depends_on:
      postgres:
        condition: service_healthy

networks:
  homelab_core:
    external: true
  homelab_dev:
    name: homelab_dev
    driver: bridge
```

### Migration Options
- **Fresh install**: Point to new Postgres, Gitea auto-creates schema
- **Import**: Export from old DB, import to new Postgres (complex)

### Traefik Labels
```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.gitea.rule=Host(`gitea.justinglittle.com`)"
  - "traefik.http.routers.gitea.entrypoints=websecure"
  - "traefik.http.routers.gitea.tls.certresolver=cloudflare"
  - "traefik.http.services.gitea.loadbalancer.server.port=3000"
```

## 2.2 Migrate N8N

### Backup Existing
```bash
# Export all workflows via N8N UI
# Settings > Export Workflows > Download all

# Backup credentials (if any)
```

### Update Compose
```yaml
# stacks/automation/n8n/docker-compose.yml
services:
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    restart: always
    networks:
      - homelab_core
      - homelab_automation
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=n8n.justinglittle.com
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://n8n.justinglittle.com/
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=${POSTGRES_USER}
      - DB_POSTGRESDB_PASSWORD=${N8N_DB_PASSWORD}
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
    env_file:
      - ../../.env
    volumes:
      - /mnt/volumes/n8n/data:/home/node/.n8n

networks:
  homelab_core:
    external: true
  homelab_automation:
    name: homelab_automation
    driver: bridge
```

### Import Workflows
1. Start N8N with new config
2. Go to Settings > Import Workflows
3. Upload exported workflows

## 2.3 Migrate OpenWebUI

### Backup Existing
```bash
# Backup SQLite if used, or existing Postgres
docker exec openwebui-db pg_dump -U postgres openwebui > openwebui_backup.sql

# Backup files
cp -r /mnt/volumes/docker-volumes/openwebui /mnt/volumes/openwebui_backup/
```

### Update Compose
```yaml
# stacks/ai-core/openwebui/docker-compose.yml
services:
  openwebui:
    image: openwebui/openwebui:main
    container_name: openwebui
    restart: always
    networks:
      - homelab_core
      - homelab_ai-core
    ports:
      - "8080:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
      - WEBUI_SECRET_KEY=${OPENWEBUI_SECRET_KEY}
      - DB_TYPE=postgres
      - DB_HOST=postgres
      - DB_PORT=5432
      - DB_NAME=openwebui
      - DB_USER=${POSTGRES_USER}
      - DB_PASS=${OPENWEBUI_DB_PASSWORD}
    env_file:
      - ../../.env
    volumes:
      - /mnt/volumes/openwebui/data:/app/backend/data

networks:
  homelab_core:
    external: true
  homelab_ai-core:
    name: homelab_ai-core
    driver: bridge
```

## 2.4 Configure Dockhand

```yaml
# stacks/core/dockhand/docker-compose.yml
services:
  dockhand:
    image: quinbuild/dockhand:latest
    container_name: dockhand
    restart: always
    networks:
      - homelab_core
    ports:
      - "9090:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - DOCKER_HOST=unix:///var/run/docker.sock
      - GITEA_URL=https://gitea.justinglittle.com
      - GITEA_TOKEN=${GITEA_ACCESS_TOKEN}
    env_file:
      - ../../.env
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dockhand.rule=Host(`dockhand.justinglittle.com`)"
      - "traefik.http.routers.dockhand.entrypoints=websecure"
      - "traefik.http.routers.dockhand.tls.certresolver=cloudflare"
```

### Configure Dockhand Stacks
1. Connect to Gitea repo `homelab-config`
2. Configure auto-deploy from changes to `/stacks/`
3. Set up webhook for auto-updates

## Validation Checklist

- [ ] Gitea migrated to unified Postgres, accessible
- [ ] N8N migrated, workflows imported, accessible
- [ ] OpenWebUI migrated, accessible
- [ ] All services behind Traefik with SSL
- [ ] Dockhand connected to Gitea repo

## Post-Phase 2 Checklist

- [ ] Gitea serving via `gitea.justinglittle.com`
- [ ] N8N serving via `n8n.justinglittle.com`
- [ ] OpenWebUI serving via `ai.justinglittle.com`
- [ ] Old database containers removed
- [ ] Dockhand can deploy from Gitea
- [ ] All secrets in Vaultwarden

---

*Last Updated: 2026-02-15*
