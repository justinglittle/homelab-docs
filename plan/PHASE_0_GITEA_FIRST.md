# Phase 0: Gitea First - Implementation

> Goal: Set up Gitea with MCP so OpenCode can access docs/configs

## Current Issues

The existing Gitea MCP container is in a restart loop due to:
1. Wrong environment variable name: `GITEA_TOKEN` → should be `GITEA_ACCESS_TOKEN`
2. Missing `GITEA_HOST` variable
3. Wrong image: `gitea/gitea-mcp-server` → should be `docker.gitea.com/gitea-mcp-server`

## Fixed Docker Compose

Replace the existing Gitea MCP section with this:

```yaml
services:
  gitea:
    image: gitea/gitea:latest
    container_name: gitea
    restart: always
    networks:
      - gitea
    volumes:
      - /mnt/volumes/docker-volumes/gitea/gitea/data:/var/lib/gitea
      - /mnt/volumes/docker-volumes/gitea/gitea/config:/etc/gitea
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "3005:3000"
      - "2222:22"
    environment:
      - GITEA__database__DB_TYPE=postgres
      - GITEA__database__HOST=db:5432
      - GITEA__database__NAME=gitea
      - GITEA__database__USER=gitea
      - GITEA__database__PASSWD=gitea
    depends_on:
      - db

  gitea-mcp:
    image: docker.gitea.com/gitea-mcp-server:latest
    container_name: gitea-mcp
    restart: always
    networks:
      - gitea
    ports:
      - "3006:3000"
    environment:
      - GITEA_HOST=http://gitea:3000
      - GITEA_ACCESS_TOKEN=b9a1dc1853ae5bf6a35ba9fb0937ad1d98f85210
    depends_on:
      - gitea

  db:
    image: postgres:14
    container_name: gitea-db
    restart: always
    networks:
      - gitea
    environment:
      - POSTGRES_USER=gitea
      - POSTGRES_PASSWORD=gitea
      - POSTGRES_DB=gitea
    volumes:
      - /mnt/volumes/docker-volumes/gitea/postgres:/var/lib/postgresql/data

networks:
  gitea:
    driver: bridge
```

## Changes Made

| Change | Before | After |
|--------|--------|-------|
| Image | `gitea/gitea-mcp-server:latest` | `docker.gitea.com/gitea-mcp-server:latest` |
| Token env | `GITEA_TOKEN` | `GITEA_ACCESS_TOKEN` |
| Host env | Missing | `GITEA_HOST=http://gitea:3000` |
| Port exposed | Not exposed | `3006:3000` |

## Steps to Apply

```bash
# 1. Navigate to Gitea compose directory
cd /path/to/gitea/docker-compose

# 2. Stop existing containers
docker compose down

# 3. Update docker-compose.yml with the fixed version above

# 4. Start containers
docker compose up -d

# 5. Check logs
docker logs gitea-mcp
```

## Verify MCP is Working

```bash
# Check container is running (not restarting)
docker ps | grep gitea-mcp

# Should show: gitea-mcp   docker.gitea.com/gitea-mcp-server   "gitea-mcp-server"   Up

# Check logs for errors
docker logs gitea-mcp
```

## Connect OpenCode to Gitea MCP

Once Gitea MCP is running, add this to OpenCode config:

```json
{
  "mcpServers": {
    "gitea": {
      "url": "http://192.168.2.41:3006/mcp",
      "headers": {
        "Authorization": "Bearer b9a1dc1853ae5bf6a35ba9fb0937ad1d98f85210"
      }
    }
  }
}
```

## Create Initial Repos

After MCP is connected, create these repos in Gitea:

1. **homelab-config** - Docker compose files, stack definitions
2. **homelab-docs** - This documentation, architecture docs

## Initial Files to Commit

### homelab-config/
```
homelab-config/
├── .env.example           # Template for secrets
├── stacks/
│   ├── core/
│   │   └── docker-compose.yml
│   ├── gitea/
│   │   └── docker-compose.yml
│   └── ...
└── README.md
```

### homelab-docs/
```
homelab-docs/
├── plan/
│   └── HOMELAB_2.0.md
├── architecture/
│   └── networking.md
├── automation/
│   └── workflows.md
└── README.md
```

## Post-Phase 0 Checklist

- [ ] Gitea MCP container is running (not restarting)
- [ ] OpenCode can connect to Gitea MCP
- [ ] `homelab-config` repo created with initial structure
- [ ] `homelab-docs` repo created with plan document

---

*Last Updated: 2026-02-15*
