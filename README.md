# Homelab 2.0 - Documentation

Welcome to the Homelab 2.0 documentation hub.

## Overview

This repository contains the planning and architectural documentation for the AI Second Brain homelab setup.

## Contents

### Planning Documents (`plan/`)
- `HOMELAB_2.0.md` - Master plan overview
- `PHASE_0_GITEA_FIRST.md` - Initial Gitea setup
- `PHASE_1_FOUNDATION.md` - Core infrastructure
- `PHASE_2_CORE_MIGRATION.md` - Service migrations
- `PHASE_3_STACK_REORG.md` - Stack reorganization
- `PHASE_4_MEDIA_STACK.md` - Media services
- `PHASE_5_SELF_DOCUMENTING.md` - Self-documenting workflows
- `PHASE_6_JEFF.md` - Second Brain deployment

### Architecture (`architecture/`)
- `NETWORKING.md` - Port allocation and Traefik config
- `SECRETS.md` - Secrets management strategy

### Applications (`apps/`)
- `JEFF.md` - Second Brain dashboard specification

## Goals

- Self-hosted AI Second Brain
- Full MCP integration for interoperability
- Self-documenting and self-healing
- Unified database approach
- Ephemeral data storage on NAS

## Domains

- `jeff.justinglittle.com` - Main dashboard
- `gitea.justinglittle.com` - Git & docs
- `n8n.justinglittle.com` - Automation
- `ai.justinglittle.com` - AI Chat

## Tech Stack

- **Container**: Docker
- **Reverse Proxy**: Traefik
- **Database**: Postgres (unified) + Supabase (vectors)
- **LLM**: Ollama
- **Chat**: OpenWebUI
- **Automation**: N8N
- **Git**: Gitea
- **MCP**: ContextForge gateway
- **Dashboard**: Custom SvelteKit app (Jeff)

---

*Last Updated: 2026-02-15*
