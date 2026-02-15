# Jeff - Second Brain

> Custom Homelab Dashboard at `jeff.justinglittle.com`

## Overview

Jeff is a custom SvelteKit web application serving as the central hub for the Homelab 2.0. It aggregates information from all services and provides a unified interface for:
- Service management
- AI Chat
- RAG pipelines
- Automation monitoring
- Notifications
- Custom workflows

## Tech Stack

- **Framework**: SvelteKit (SSR + SPA)
- **Styling**: TailwindCSS
- **Database**: Postgres (unified) or Supabase
- **Deployment**: Docker (Node.js)

## Architecture

```
Jeff (SvelteKit)
│
├── Components
│   ├── Dashboard/          # Main dashboard widgets
│   ├── Chat/               # Chat interfaces
│   ├── Docs/               # Markdown viewer
│   ├── RAG/                # Pipeline status
│   ├── N8N/                # Workflow widgets
│   ├── Alerts/             # ntfy integration
│   └── UI/                 # Shared components
│
├── Routes
│   ├── /                   # Dashboard
│   ├── /chat               # AI Chat
│   ├── /docs               # Docs viewer
│   ├── /rag                # RAG status
│   ├── /n8n                # Workflows
│   ├── /image              # Image generation
│   ├── /todos              # Kanban
│   ├── /alerts             # Alert feed
│   └── /admin              # System health
│
├── Lib
│   ├── api/                # External API clients
│   ├── stores/             # Svelte stores
│   └── utils/              # Helpers
│
└── Static
    └── assets/
```

## Page Specifications

### / - Dashboard

Main landing page with customizable widgets:

| Widget | Data Source | Description |
|--------|-------------|-------------|
| Quick Links | Static config | Links to all services |
| System Status | Docker API | Container health |
| Recent Alerts | ntfy | Latest notifications |
| n8n Stats | n8n API | Workflow execution counts |
| RAG Status | Supabase | Active pipelines |
| TODOs | Local/Supabase | Pending tasks |

### /chat - AI Chat

**Hybrid approach:**

1. **OpenWebUI Embed**
   - Full-featured chat via iframe
   - URL: `ai.justinglittle.com`
   - Pros: Complete features, all models
   - Cons: iframe, less integrated

2. **Custom Lightweight Chat**
   - Direct Ollama API integration
   - Custom UI matching Jeff design
   - Quick access, no iframe
   - Toggle between modes

**Custom Chat Features:**
- Model selector (Ollama models)
- Chat history (stored in Postgres)
- Markdown rendering
- Code syntax highlighting

### /docs - Documentation Viewer

| Feature | Implementation |
|---------|----------------|
| Source | Gitea Wiki API or repo files |
| Rendering | markdown-it or unified |
| Navigation | Sidebar with file tree |
| Search | Client-side or API |

**Flow:**
1. Fetch docs from Gitea repo
2. Render Markdown to HTML
3. Cache locally for performance

### /rag - RAG Pipeline Status

| Metric | Source |
|--------|--------|
| Active pipelines | Supabase (pgvector) |
| Document count | Supabase |
| Recent queries | Supabase |
| Collection status | Supabase |

**Features:**
- List all RAG collections
- View recent queries/responses
- Add new documents (via Docling)
- Status indicators (healthy/degraded)

### /n8n - Automation

| Widget | Data Source |
|--------|-------------|
| Workflow list | n8n API |
| Recent executions | n8n API |
| Failed workflows | n8n API |
| Quick triggers | n8n webhooks |

**Actions:**
- View workflow details
- Trigger workflows via button
- View execution history

### /image - Image Generation

| Feature | Implementation |
|---------|----------------|
| ComfyUI integration | REST API |
| Queue status | ComfyUI API |
| Image gallery | Local storage |

**Flow:**
1. Select model/prompt
2. Submit to ComfyUI
3. Poll for completion
4. Display result

### /todos - Task Management

- Custom kanban board
- Drag and drop
- Categories: HomeLab, Jeff, Personal
- Due dates, priorities
- Stored in Postgres

### /alerts - Notification Feed

- Real-time ntfy subscription
- Topic: `jeff-alerts`
- Filter by service/severity
- Mark as read/acknowledged

### /admin - System Health

| Metric | Source |
|--------|--------|
| Container status | Docker API |
| Resource usage | Docker stats |
| Disk space | Docker info |
| Service health | Individual APIs |

**Features:**
- All containers list
- Restart/stop containers
- View logs
- Resource graphs

## API Integrations

### External APIs Jeff Connects To

| Service | Purpose | Auth |
|---------|---------|------|
| Docker Socket | Container management | Socket mount |
| Gitea | Docs fetching | PAT |
| N8N | Workflow stats/trigger | API key |
| Ollama | Chat | HTTP |
| Supabase | RAG data | Service key |
| ntfy | Alerts | Auth token |

## Data Models

### Chat History (Postgres)
```sql
CREATE TABLE chat_messages (
  id SERIAL PRIMARY KEY,
  session_id VARCHAR(255),
  role VARCHAR(20),
  content TEXT,
  model VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW()
);
```

### TODOs (Postgres)
```sql
CREATE TABLE todos (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255),
  description TEXT,
  status VARCHAR(20),
  priority VARCHAR(20),
  category VARCHAR(50),
  due_date TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Deployment

```yaml
services:
  jeff:
    image: jeff:latest
    build: ./jeff
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=${JEFF_DATABASE_URL}
      - OLLAMA_HOST=${OLLAMA_HOST}
      - N8N_API_KEY=${N8N_API_KEY}
      - GITEA_TOKEN=${GITEA_ACCESS_TOKEN}
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_KEY=${SUPABASE_SERVICE_ROLE_KEY}
      - NTFY_TOKEN=${NTFY_AUTH_TOKEN}
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - homelab_core
```

## Development

### Local Development
```bash
cd jeff
npm install
npm run dev
```

### Build
```bash
npm run build
docker build -t jeff:latest .
```

## Future Enhancements

- [ ] Voice input for chat
- [ ] Mobile responsive design
- [ ] Dark/light theme toggle
- [ ] Custom widget plugins
- [ ] PWA support
- [ ] Command palette (Cmd+K)

---

*Last Updated: 2026-02-15*
