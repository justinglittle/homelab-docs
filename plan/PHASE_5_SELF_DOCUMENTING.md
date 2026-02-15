# Phase 5: Self-Documenting

> Create N8N workflows that monitor and document the environment

## Goal

Set up self-healing and self-documenting workflows:
- Health monitoring with alerts
- Auto-updating documentation
- Service discovery
- Configuration auditing

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        N8N Engine                           │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Health     │  │    Docs      │  │   Config    │     │
│  │  Monitor     │  │   Updater    │  │   Auditor   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│         │                 │                 │              │
│         └─────────────────┼─────────────────┘              │
│                           │                                │
│          ┌────────────────┼────────────────┐               │
│          ▼                ▼                ▼               │
│     ┌─────────┐    ┌───────────┐    ┌──────────┐          │
│     │  ntfy   │    │  Gitea    │    │  Jeff    │          │
│     │(alerts) │    │  (wiki)   │    │(dashboard│          │
│     └─────────┘    └───────────┘    └──────────┘          │
└─────────────────────────────────────────────────────────────┘
```

## 5.1 Health Check Workflow

### Trigger: Every 5 minutes

```yaml
# N8N Workflow: health-monitor
name: Homelab Health Monitor
trigger:
  type: schedule
  cron: "*/5 * * * *"

nodes:
  1. Docker - Get Container Stats
     - endpoint: unix:///var/run/docker.sock
     - action: getContainerStatus
  
  2. IF: Any container status != "running"
     - Send ntfy alert
     - Update status in Jeff
  
  3. Docker - Get Container List
     - Get all containers
  
  4. HTTP Request - Check Traefik
     - URL: http://traefik:8080/api/http/routers
     - Check router status
  
  5. HTTP Request - Check Postgres
     - URL: postgres:5432
     - pg_isready check
  
  6. Format Report
     - JSON with all statuses
  
  7. ntfy - Send Daily Summary
     - Topic: jeff-alerts
     - Only send if issues found
  
  8. Gitea - Update Wiki
     - Repo: homelab-docs
     - Page: system/health.md
     - Content: formatted report
```

### Alert Topics
- `jeff-alerts` - All alerts
- `health` - Container status
- `backups` - Backup results
- `n8n` - Workflow failures

## 5.2 Service Discovery Workflow

### Trigger: Daily at 6 AM

```yaml
# N8N Workflow: service-discovery
name: Service Discovery

nodes:
  1. Docker - List Containers
     - Get all containers with labels
  
  2. Docker - Inspect Networks
     - Get all networks
  
  3. Extract Service Metadata
     - From labels: service.name, service.type
     - Extract Traefik routes
  
  4. Generate Service Map (Markdown)
     - Table of all services
     - URLs, ports, status
  
  5. Gitea - Update Wiki
     - Repo: homelab-docs
     - Page: architecture/services.md
     - Content: service map
  
  6. Jeff - Update Service Cache
     - POST to Jeff API /api/services
     - Update service list
```

### Service Map Output Format
```markdown
## Active Services

| Service | URL | Port | Stack | Status |
|---------|-----|------|-------|--------|
| Gitea | gitea.justinglittle.com | 3000 | dev | running |
| N8N | n8n.justinglittle.com | 5678 | automation | running |
| Jeff | jeff.justinglittle.com | 3000 | web | running |
```

## 5.3 Config Auditor

### Trigger: Daily at 7 AM

```yaml
# N8N Workflow: config-auditor
name: Configuration Auditor

nodes:
  1. GitHub - Clone homelab-config
     - Repo: homelab-config
     - Branch: main
  
  2. Code - Scan for Hardcoded Secrets
     - Tools: grep, truffleHog
     - Patterns: password=, API_KEY=, token=
  
  3. IF: Secrets found
     - ntfy alert (topic: security)
     - Create issue in homelab-docs
  
  4. Docker - Inspect Running Containers
     - Check for missing labels
     - Check network isolation
  
  5. Generate Audit Report
     - Compliance status
     - Issues found
  
  6. Gitea - Update Wiki
     - Page: security/audit.md
     - Content: audit report
```

### Security Checks
- No hardcoded passwords in compose files
- All services behind Traefik
- Proper network isolation
- Vaultwarden usage
- ntfy auth enabled

## 5.4 Backup Verification

```yaml
# N8N Workflow: backup-verification
name: Backup Verification

nodes:
  1. Schedule - Daily at 8 AM
  
  2. NAS - Check Backup Files
     - Check /mnt/backups/postgres/
     - Check /mnt/backups/supabase/
     - Check /mnt/backups/n8n/
  
  3. IF: No backups in 24h
     - ntfy alert (topic: backups, priority: high)
  
  4. Database - Test Restore
     - pg_dump to temp
     - Verify checksum
  
  5. Gitea - Log Backup Status
     - Update wiki: operations/backups.md
  
  6. Jeff - Update Dashboard
     - PUT /api/backups/status
```

## 5.5 Documentation Update

### Daily Wiki Update Content

```markdown
# Homelab Status - {{date}}

## System Health
- Containers: {{running}}/{{total}} running
- Uptime: {{uptime}}

## Services
{{service_map}}

## Recent Alerts
{{recent_alerts}}

## Backup Status
{{backup_status}}
```

## 5.6 Self-Healing Actions

```yaml
# Auto-restart Failed Containers
nodes:
  1. Docker - Get Container Status
     Filter: status != running
  
  2. IF: container status == restarting
     - Wait 60 seconds
  
  3. Docker - Restart Container
     - action: restart
  
  4. ntfy - Notify
     - Topic: jeff-alerts
     - Message: Container restarted: {{container}}
```

## Validation Checklist

- [ ] Health monitor running (5 min intervals)
- [ ] Service discovery runs daily
- [ ] Config auditor runs daily
- [ ] Backup verification runs daily
- [ ] Wiki pages updating correctly
- [ ] ntfy alerts working
- [ ] Jeff dashboard reflects updates

## Post-Phase 5 Checklist

- [ ] All N8N workflows tested
- [ ] Alerts arriving in ntfy
- [ ] Wiki auto-updating
- [ ] Jeff showing live status
- [ ] Self-healing actions working

---

*Last Updated: 2026-02-15*
