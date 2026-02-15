# Phase 6: Jeff - Second Brain

> Deploy the custom dashboard application

## Goal

Deploy the custom Second Brain application with all features:
- Dashboard with widgets
- AI Chat (hybrid)
- Documentation viewer
- RAG pipeline status
- n8n integration
- Image generation panel
- Todos/kanban
- Alert feed
- Admin panel

## Prerequisites

- [ ] Phase 5 Complete (self-documenting working)
- [ ] All APIs accessible (Gitea, N8N, Supabase, ntfy)
- [ ] Docker socket accessible

## 6.1 Project Setup

```bash
# Initialize SvelteKit project
npm create svelte@latest jeff
cd jeff
npm install

# Install dependencies
npm install @sveltejs/adapter-node
npm install tailwindcss postcss autoprefixer
npm install @supabase/supabase-js
npm install marked
npm install socket.io-client
```

### Directory Structure
```
jeff/
├── src/
│   ├── routes/
│   │   ├── +page.svelte          # Dashboard
│   │   ├── +layout.svelte        # Main layout
│   │   ├── chat/
│   │   │   └── +page.svelte
│   │   ├── docs/
│   │   │   └── +page.svelte
│   │   ├── rag/
│   │   │   └── +page.svelte
│   │   ├── n8n/
│   │   │   └── +page.svelte
│   │   ├── image/
│   │   │   └── +page.svelte
│   │   ├── todos/
│   │   │   └── +page.svelte
│   │   ├── alerts/
│   │   │   └── +page.svelte
│   │   └── admin/
│   │       └── +page.svelte
│   ├── lib/
│   │   ├── api/
│   │   │   ├── docker.js
│   │   │   ├── gitea.js
│   │   │   ├── n8n.js
│   │   │   ├── ollama.js
│   │   │   ├── supabase.js
│   │   │   └── ntfy.js
│   │   ├── stores/
│   │   │   └── services.js
│   │   └── utils/
│   └── app.html
├── static/
├── Dockerfile
├── package.json
└── svelte.config.js
```

## 6.2 Docker Compose

```yaml
# stacks/web/jeff/docker-compose.yml
services:
  jeff:
    build:
      context: ./jeff
      dockerfile: Dockerfile
    container_name: jeff
    restart: always
    networks:
      - homelab_core
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - PORT=3000
      - DATABASE_URL=${JEFF_DATABASE_URL}
      - OLLAMA_HOST=${OLLAMA_HOST}
      - N8N_API_KEY=${N8N_API_KEY}
      - GITEA_TOKEN=${GITEA_ACCESS_TOKEN}
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_KEY=${SUPABASE_SERVICE_ROLE_KEY}
      - NTFY_TOKEN=${NTFY_AUTH_TOKEN}
      - COMFYUI_HOST=${COMFYUI_HOST}
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    env_file:
      - ../../.env
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.jeff.rule=Host(`jeff.justinglittle.com`)"
      - "traefik.http.routers.jeff.entrypoints=websecure"
      - "traefik.http.routers.jeff.tls.certresolver=cloudflare"
      - "traefik.http.services.jeff.loadbalancer.server.port=3000"

networks:
  homelab_core:
    external: true
```

## 6.3 Route Implementations

### Dashboard (/)

```svelte
<!-- src/routes/+page.svelte -->
<script>
  import { onMount } from 'svelte';
  import ServiceWidget from '$lib/components/ServiceWidget.svelte';
  import AlertFeed from '$lib/components/AlertFeed.svelte';
  import QuickLinks from '$lib/components/QuickLinks.svelte';
  
  let services = [];
  let alerts = [];
  
  onMount(async () => {
    const res = await fetch('/api/services');
    services = await res.json();
    
    const alertsRes = await fetch('/api/alerts');
    alerts = await alertsRes.json();
  });
</script>

<div class="grid grid-cols-3 gap-4">
  <QuickLinks />
  <ServiceWidget {services} />
  <AlertFeed {alerts} />
</div>
```

### Chat (/chat)

```svelte
<!-- src/routes/chat/+page.svelte -->
<script>
  let messages = [];
  let input = '';
  let model = 'llama3.2';
  
  async function sendMessage() {
    messages = [...messages, { role: 'user', content: input }];
    
    const res = await fetch(`${import.meta.env.VITE_OLLAMA_HOST}/api/chat`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model,
        messages,
        stream: false
      })
    });
    
    const data = await res.json();
    messages = [...messages, { role: 'assistant', content: data.message.content }];
    input = '';
  }
</script>

<div class="chat-container">
  <div class="messages">
    {#each messages as msg}
      <div class="message {msg.role}">{msg.content}</div>
    {/each}
  </div>
  
  <div class="input-area">
    <select bind:value={model}>
      <option value="llama3.2">Llama 3.2</option>
      <option value="mistral">Mistral</option>
    </select>
    <input bind:value={input} on:keydown={(e) => e.key === 'Enter' && sendMessage()} />
    <button on:click={sendMessage}>Send</button>
  </div>
</div>
```

### Docs (/docs)

```javascript
// src/routes/docs/+page.server.js
import { marked } from 'marked';
import { GITEA_TOKEN, GITEA_URL } from '$env/static/private';

export async function load() {
  const res = await fetch(`${GITEA_URL}/repos/homelab/docs/contents`, {
    headers: {
      'Authorization': `token ${GITEA_TOKEN}`
    }
  });
  
  const files = await res.json();
  
  return { files };
}

export const actions = {
  loadContent: async ({ request }) => {
    const data = await request.formData();
    const path = data.get('path');
    
    const res = await fetch(`${GITEA_URL}/repos/homelab/docs/contents/${path}`, {
      headers: {
        'Authorization': `token ${GITEA_TOKEN}`
      }
    });
    
    const file = await res.json();
    const content = Buffer.from(file.content, 'base64').toString('utf-8');
    const html = marked(content);
    
    return { html };
  }
};
```

### n8n (/n8n)

```javascript
// src/routes/n8n/+page.server.js
import { N8N_API_KEY } from '$env/static/private';

export async function load() {
  const res = await fetch('http://n8n:5678/api/workflows', {
    headers: {
      'X-N8N-API-KEY': N8N_API_KEY
    }
  });
  
  const workflows = await res.json();
  
  return { workflows: workflows.data };
}
```

## 6.4 API Endpoints

### /api/services
```javascript
// Returns all services with status
GET /api/services
```

### /api/alerts
```javascript
// Returns recent ntfy messages
GET /api/alerts?topic=jeff-alerts&limit=10
```

### /api/chat
```javascript
// Proxy to Ollama
POST /api/chat
Body: { model, messages }
```

### /api/rag
```javascript
// Query Supabase for RAG status
GET /api/rag/collections
```

### /api/n8n/trigger
```javascript
// Trigger N8N workflow
POST /api/n8n/trigger
Body: { workflowId }
```

### /api/image/generate
```javascript
// Generate image via ComfyUI
POST /api/image/generate
Body: { prompt, workflow }
```

## 6.5 Database Schema

```sql
-- Chat sessions
CREATE TABLE chat_sessions (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255),
  model VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE chat_messages (
  id SERIAL PRIMARY KEY,
  session_id INTEGER REFERENCES chat_sessions(id),
  role VARCHAR(20),
  content TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- TODOs
CREATE TABLE todos (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255),
  description TEXT,
  status VARCHAR(20) DEFAULT 'todo',
  priority VARCHAR(20) DEFAULT 'medium',
  category VARCHAR(50),
  due_date TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Custom pages
CREATE TABLE pages (
  id SERIAL PRIMARY KEY,
  slug VARCHAR(255) UNIQUE,
  title VARCHAR(255),
  content TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

## 6.6 Build & Deploy

```bash
# Build
npm run build

# Create Dockerfile
cat > Dockerfile <<EOF
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["node", "build/index.js"]
EOF

# Build image
docker build -t jeff:latest ./jeff

# Push to registry (optional)
docker tag jeff:latest registry.justinglittle.com/jeff:latest
docker push registry.justinglittle.com/jeff:latest
```

## Validation Checklist

- [ ] Jeff builds successfully
- [ ] Accessible at `jeff.justinglittle.com`
- [ ] Dashboard loads with widgets
- [ ] Chat works (both modes)
- [ ] Docs viewer loads from Gitea
- [ ] RAG status displays
- [ ] n8n workflows visible
- [ ] Image generation works
- [ ] Todos can be created
- [ ] Alerts display from ntfy
- [ ] Admin shows container status

## Post-Phase 6 Checklist

- [ ] All routes working
- [ ] Mobile responsive
- [ ] Dark/light theme
- [ ] Performance acceptable
- [ ] All integrations tested
- [ ] Deployed via Dockhand

---

*Last Updated: 2026-02-15*
