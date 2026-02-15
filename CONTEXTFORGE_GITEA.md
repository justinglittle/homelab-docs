# ContextForge + Gitea Setup

## Overview

Instead of running gitea-mcp-server, we'll use ContextForge to expose Gitea's REST API as MCP tools.

## Quick Start

```bash
# Run ContextForge
docker run -d --name contextforge \
  -p 4444:4444 \
  -e BASIC_AUTH_PASSWORD=changeme \
  -e JWT_SECRET_KEY=your-secret-key-at-least-32-characters \
  -e MCPGATEWAY_UI_ENABLED=true \
  -e MCPGATEWAY_ADMIN_API_ENABLED=true \
  mcp ContextForge/mcp-contextforge-gateway:latest
```

## Configure Gitea as REST-to-MCP

After starting, access the Admin UI at `http://localhost:4444` and:

1. Go to **Virtual Servers**
2. Add new → **REST API**
3. Configure:

```
Name: gitea
Base URL: http://192.168.2.41:3005/api/v1
Auth: Bearer Token
Token: 140f2b2814929c74170af5653e31b91223735d04
```

4. Define tools or use auto-discovery

## Docker Compose

```yaml
services:
  contextforge:
    image: mcp ContextForge/mcp-contextforge-gateway:latest
    container_name: contextforge
    restart: always
    ports:
      - "4444:4444"
    environment:
      - BASIC_AUTH_PASSWORD=${CF_PASSWORD}
      - JWT_SECRET_KEY=${CF_JWT_SECRET}
      - MCPGATEWAY_UI_ENABLED=true
      - MCPGATEWAY_ADMIN_API_ENABLED=true
      - PLATFORM_ADMIN_EMAIL=admin@justinglittle.com
      - PLATFORM_ADMIN_PASSWORD=${CF_ADMIN_PASSWORD}
    volumes:
      - contextforge_data:/data
```

## Connect OpenCode

Once configured, add to OpenCode MCP config:

```json
{
  "mcpServers": {
    "gitea": {
      "url": "http://192.168.2.41:4444/mcp",
      "headers": {
        "Authorization": "Bearer <your-jwt-token>"
      }
    }
  }
}
```

## Alternative: Direct REST Tools

You can also call Gitea API directly without MCP using the API wrapper:

```bash
# List repos
curl -H "Authorization: token 140f2b2814929c74170af5653e31b91223735d04" \
  "http://192.168.2.41:3005/api/v1/user/repos"

# Get user
curl -H "Authorization: token 140f2b2814929c74170af5653e31b91223735d04" \
  "http://192.168.2.41:3005/api/v1/user"

# Create repo
curl -X POST -H "Authorization: token 140f2b2814929c74170af5653e31b91223735d04" \
  -H "Content-Type: application/json" \
  "http://192.168.2.41:3005/api/v1/user/repos" \
  -d '{"name":"test-repo","description":"Test"}'
```
