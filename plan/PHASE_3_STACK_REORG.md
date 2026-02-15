# Phase 3: Stack Reorganization

> Deploy AI stack, MCPs, Docling, Supabase, and Silverbullet

## Goal

Organize services into logical stacks with proper MCP integration:
- AI Core: Ollama + OpenWebUI + MCPO
- Automation: N8N + MCPs + Docling
- MCP Gateway: ContextForge
- Docs: Silverbullet

## 3.1 AI Core Stack

### Ollama
```yaml
# stacks/ai-core/ollama/docker-compose.yml
services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: always
    networks:
      - homelab_core
      - homelab_ai-core
    volumes:
      - /mnt/volumes/ollama/models:/root/.ollama
      - /mnt/volumes/ollama/data:/data
    environment:
      - OLLAMA_HOST=0.0.0.0:11434
      - OLLAMA_MODELS=/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

networks:
  homelab_core:
    external: true
  homelab_ai-core:
    name: homelab_ai-core
    driver: bridge
```

### MCPO (MCP for Ollama)
```yaml
# stacks/ai-core/mcpo/docker-compose.yml
services:
  mcpo:
    image: mcpo:latest  # Build from source or use existing
    container_name: mcpo
    restart: always
    networks:
      - homelab_core
      - homelab_ai-core
    ports:
      - "3001:3000"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
      - MCPO_HOST=0.0.0.0:3000
      - MCPO_MCP_HOST=0.0.0.0:3001
    env_file:
      - ../../.env

networks:
  homelab_core:
    external: true
  homelab_ai-core:
    external: true
```

### OpenWebUI (already deployed in Phase 2)
Ensure connection to Ollama is working.

## 3.2 Automation Stack

### N8N MCP Server
```yaml
# stacks/automation/n8n-mcp/docker-compose.yml
services:
  n8n-mcp:
    image: n8n-mcp:latest  # Build from n8n/mcp
    container_name: n8n-mcp
    restart: always
    networks:
      - homelab_core
      - homelab_automation
    ports:
      - "5002:3000"
    environment:
      - N8N_HOST=n8n.justinglittle.com
      - N8N_API_KEY=${N8N_API_KEY}
      - MCPO_HOST=0.0.0.0:3000
    env_file:
      - ../../.env

networks:
  homelab_core:
    external: true
  homelab_automation:
    external: true
```

### Docling
```yaml
# stacks/automation/docling/docker-compose.yml
services:
  docling:
    image: ds4sd/docling:latest
    container_name: docling
    restart: always
    networks:
      - homelab_core
      - homelab_automation
    ports:
      - "3002:8080"
    volumes:
      - /mnt/volumes/docling/data:/data
    environment:
      - DOCLING_HOST=0.0.0.0:8080

networks:
  homelab_core:
    external: true
  homelab_automation:
    external: true
```

### Docling MCP
```yaml
# stacks/automation/docling-mcp/docker-compose.yml
services:
  docling-mcp:
    image: docling-mcp:latest
    container_name: docling-mcp
    restart: always
    networks:
      - homelab_core
      - homelab_automation
    ports:
      - "5003:3000"
    environment:
      - DOCLING_HOST=http://docling:8080

networks:
  homelab_core:
    external: true
  homelab_automation:
    external: true
```

## 3.3 MCP Gateway Stack

### ContextForge
```yaml
# stacks/mcp-gateway/contextforge/docker-compose.yml
services:
  contextforge:
    image: contextforge/contextforge:latest
    container_name: contextforge
    restart: always
    networks:
      - homelab_core
    ports:
      - "3100:3100"
    environment:
      - CF_HOST=0.0.0.0:3100
      - CF_MCP_SERVICES=gitea,n8n,docling,ollama,supabase
    env_file:
      - ../../.env
    volumes:
      - /mnt/volumes/contextforge/data:/data
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.contextforge.rule=Host(`mcp.justinglittle.com`)"
      - "traefik.http.routers.contextforge.entrypoints=websecure"
      - "traefik.http.routers.contextforge.tls.certresolver=cloudflare"

networks:
  homelab_core:
    external: true
```

### Supabase MCP
```yaml
# stacks/mcp-gateway/supabase-mcp/docker-compose.yml
services:
  supabase-mcp:
    image: supabase-mcp:latest
    container_name: supabase-mcp
    restart: always
    networks:
      - homelab_core
      - homelab_mcp-gateway
    ports:
      - "5004:3000"
    environment:
      - SUPABASE_HOST=supabase:5432
      - SUPABASE_DB=postgres
      - SUPABASE_USER=postgres
      - SUPABASE_PASSWORD=${SUPABASE_POSTGRES_PASSWORD}

networks:
  homelab_core:
    external: true
  homelab_mcp-gateway:
    name: homelab_mcp-gateway
    driver: bridge
```

## 3.4 Rebuild Supabase

### Backup Existing
```bash
# Export existing Supabase data
docker exec supabase-db pg_dump -U postgres > supabase_backup.sql

# Export vector data specifically
docker exec supabase-db psql -U postgres -c "\dt"  # List tables
```

### Deploy New Supabase
```yaml
# stacks/database/supabase/docker-compose.yml
services:
  supabase:
    image: supabase/supabase:latest
    container_name: supabase
    restart: always
    networks:
      - homelab_core
      - homelab_database
    ports:
      - "5432:5432"
      - "80:8000"
    environment:
      - POSTGRES_PASSWORD=${SUPABASE_POSTGRES_PASSWORD}
      - JWT_SECRET=${SUPABASE_JWT_SECRET}
      - ANON_KEY=${SUPABASE_ANON_KEY}
      - SERVICE_ROLE_KEY=${SUPABASE_SERVICE_ROLE_KEY}
    volumes:
      - /mnt/volumes/supabase/data:/var/lib/postgresql/data
      - /mnt/volumes/supabase/storage:/var/lib/storage

networks:
  homelab_core:
    external: true
  homelab_database:
    name: homelab_database
    driver: bridge
```

### Migrate Data
```bash
# Import existing data
docker exec -i supabase-db psql -U postgres < supabase_backup.sql
```

## 3.5 Docs Stack

### Silverbullet
```yaml
# stacks/docs/silverbullet/docker-compose.yml
services:
  silverbullet:
    image: silverbullet/space:latest
    container_name: silverbullet
    restart: always
    networks:
      - homelab_core
      - homelab_docs
    ports:
      - "3030:3000"
    volumes:
      - /mnt/volumes/silverbullet/data:/space
    environment:
      - SB_HOST=0.0.0.0:3000
      - PLUG_github_TOKEN=${GITEA_ACCESS_TOKEN}
      - PLUG_github_SERVER=https://gitea.justinglittle.com
    env_file:
      - ../../.env
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.silverbullet.rule=Host(`docs.justinglittle.com`)"
      - "traefik.http.routers.silverbullet.entrypoints=websecure"
      - "traefik.http.routers.silverbullet.tls.certresolver=cloudflare"

networks:
  homelab_core:
    external: true
  homelab_docs:
    name: homelab_docs
    driver: bridge
```

## Validation Checklist

- [ ] Ollama running and accessible internally
- [ ] OpenWebUI can connect to Ollama
- [ ] MCPO running and accessible
- [ ] N8N MCP running
- [ ] Docling running and processing
- [ ] ContextForge running with all MCPs
- [ ] Supabase rebuilt with migrated data
- [ ] Silverbullet accessible at `docs.justinglittle.com`

## Post-Phase 3 Checklist

- [ ] All MCP servers registered with ContextForge
- [ ] Ollama models pulled
- [ ] Docling processing test document
- [ ] Supabase RAG pipelines restored
- [ ] Silverbullet connected to Gitea for sync

---

*Last Updated: 2026-02-15*
