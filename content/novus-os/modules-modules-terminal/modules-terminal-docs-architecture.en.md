---
id: module-terminal-architecture
cluster: novus-os
category: modules-modules-terminal
order: 30
status: active
version: 1.0.0
title: Terminal PTY & Log Viewer — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module terminal.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/architecture.md
managed_by: sync_private_docs
---
# Terminal PTY & Log Viewer — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/terminal` (8 Go files, 2 mux routes incl. WS) + `internal/domains/runtime` (3 `/api/terminal/*` routes)
- **Legacy PHP plugin manifest (`modules/terminal/module.json`):** declares provider `Novus\Modules\Terminal\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /terminal`, `icon: terminal`, `order: 15`, `label: sidebar.terminal`)
- **Dependencies:** None

## Runtime Design Notes

- **Legacy path `/ws/console` is retired.** Active flow: `POST /api/instances/{nid}/pty-ticket` (signed with `NOVUS_PTY_TICKET_SECRET`) -> `GET /ws/instances/{nid}/pty?ticket=...` (`coder/websocket`).
- On `novus-agent`, PTY launches only executables in `NOVUS_AGENT_PTY_ALLOWED_SHELLS` (default 10 standard shells) with minimal sanitized env (`PATH`, `HOME`, `TERM`, `LANG`, `USER`, `LOGNAME`).
- Default Nginx template disables access/error logs on `/ws/instances/` and enforces `proxy_read_timeout 3600s`.
- Remember: `novus-agent`'s SSH port `:2022` is **SFTP-only** — interactive shells always go through this WebSocket PTY flow.

## Environment Variables Affecting This Module

- `NOVUS_PTY_TICKET_SECRET`
- `NOVUS_PTY_ALLOWED_ORIGINS`
- `NOVUS_AGENT_PTY_ALLOWED_SHELLS` *(on agent)*

## Source Tree Footprint (`modules/terminal/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 3 | Legacy PHP reference implementation |
| `src/Frontend/` | 3 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- WebSocket endpoint `GET /ws/instances/{nid}/pty` is documented in `panel-core/docs/api/asyncapi.ws.yaml` rather than REST `openapi_3.1.yaml`.
