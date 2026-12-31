---
id: module-terminal-index
cluster: novus-os
category: modules-modules-terminal
order: 10
status: active
version: 1.0.0
title: Terminal PTY & Log Viewer
description: Provides interactive ticket-gated browser PTY terminal sessions (`xterm`
  + WebGL addon over WebSocket `GET /ws/instances/{nid}/pty`) relayed via `novus-panel`
  to `novus-age...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/index.md
managed_by: sync_private_docs
---
# Terminal PTY & Log Viewer

> **Status:** Active (Go control-plane) · **Module ID:** `terminal` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Provides interactive ticket-gated browser PTY terminal sessions (`xterm` + WebGL addon over WebSocket `GET /ws/instances/{nid}/pty`) relayed via `novus-panel` to `novus-agent` (`NovusAgent.PtyStream`), plus structured log file browsing/tailing (`/api/terminal/{files,tail,since}`).

## Key Capabilities

- Issue single-use PTY WebSocket tickets (`POST /api/instances/{nid}/pty-ticket`).
- Stream interactive terminal I/O over `GET /ws/instances/{nid}/pty?ticket=...` (documented in `panel-core/docs/api/asyncapi.ws.yaml`).
- List, tail, and query logs by timestamp (`/api/terminal/files`, `/api/terminal/tail`, `/api/terminal/since`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 4 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (4 paths, 4 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/administration.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
- `panel-core/docs/api-reference/grpc_agent_contract.md`
