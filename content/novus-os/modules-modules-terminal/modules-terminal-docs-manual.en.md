---
id: module-terminal-manual
cluster: novus-os
category: modules-modules-terminal
order: 40
status: active
version: 1.0.0
title: Terminal PTY & Log Viewer — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module terminal.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/manual.md
managed_by: sync_private_docs
---
# Terminal PTY & Log Viewer — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `terminal` · **Version:** `1.0.0`

## 1. Overview

Provides interactive ticket-gated browser PTY terminal sessions (`xterm` + WebGL addon over WebSocket `GET /ws/instances/{nid}/pty`) relayed via `novus-panel` to `novus-agent` (`NovusAgent.PtyStream`), plus structured log file browsing/tailing (`/api/terminal/{files,tail,since}`).

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `instance.console` (for instance PTY on `/dockers/servers/:id`)
- `platform.terminal.access` (mapped together with `instance.console` to `terminal` in `allowedPanelModules` and `allowedIdentityModules`)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.terminal.connect`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Open terminal:** Navigate to **Administration -> Terminal** (`/terminal`) or click **Console** inside any running instance card (requires `platform.terminal.connect`).
2. **Verify session & timeout:** Sessions auto-close after idle/disconnect or ticket expiry; request a new ticket on reconnect.
3. **Inspect logs:** Use the log browser (`/api/terminal/files`, `/tail`, `/since`) to inspect bounded host/instance logs without spawning a full shell.

## 4. Environment & Runtime Controls

- `NOVUS_PTY_TICKET_SECRET`
- `NOVUS_PTY_ALLOWED_ORIGINS`
- `NOVUS_AGENT_PTY_ALLOWED_SHELLS` *(on agent)*

## 5. Active Control-Plane Endpoints (4 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/instances/{nid}/pty-ticket` | Issue a single-use container console ticket |
| `GET` | `/api/terminal/files` | GET /api/terminal/files |
| `GET` | `/api/terminal/since` | GET /api/terminal/since |
| `GET` | `/api/terminal/tail` | GET /api/terminal/tail |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| WebSocket 403 / Origin rejected | Confirm `NOVUS_PTY_ALLOWED_ORIGINS` matches your browser origin (`https://panel.domain.com`). |
| Ticket expired / invalid | PTY tickets are single-use and short-lived; refresh the terminal view to mint a fresh ticket. |
| Shell executable denied | Ensure the requested shell is listed in `NOVUS_AGENT_PTY_ALLOWED_SHELLS` on the agent node. |

## 7. Known Caveats

- WebSocket endpoint `GET /ws/instances/{nid}/pty` is documented in `panel-core/docs/api/asyncapi.ws.yaml` rather than REST `openapi_3.1.yaml`.

## 8. Related Guides

- `panel-core/docs/user/administration.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
- `panel-core/docs/api-reference/grpc_agent_contract.md`
