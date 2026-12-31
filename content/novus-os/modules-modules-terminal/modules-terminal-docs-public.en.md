---
id: module-terminal-public
cluster: novus-os
category: modules-modules-terminal
order: 20
status: active
version: 1.0.0
title: Terminal PTY & Log Viewer — Public Summary
description: Provides interactive ticket-gated browser PTY terminal sessions (`xterm`
  + WebGL addon over WebSocket `GET /ws/instances/{nid}/pty`) relayed via `novus-panel`
  to `novus-age...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/public.en.md
managed_by: sync_private_docs
---
# Terminal PTY & Log Viewer

- **Module ID:** `terminal`
- **Status:** Active (Go control-plane)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 4 paths (4 operations)

## Summary

Provides interactive ticket-gated browser PTY terminal sessions (`xterm` + WebGL addon over WebSocket `GET /ws/instances/{nid}/pty`) relayed via `novus-panel` to `novus-agent` (`NovusAgent.PtyStream`), plus structured log file browsing/tailing (`/api/terminal/{files,tail,since}`).

## Capabilities

- Issue single-use PTY WebSocket tickets (`POST /api/instances/{nid}/pty-ticket`).
- Stream interactive terminal I/O over `GET /ws/instances/{nid}/pty?ticket=...` (documented in `panel-core/docs/api/asyncapi.ws.yaml`).
- List, tail, and query logs by timestamp (`/api/terminal/files`, `/api/terminal/tail`, `/api/terminal/since`).

## Current Limitations & Caveats

- WebSocket endpoint `GET /ws/instances/{nid}/pty` is documented in `panel-core/docs/api/asyncapi.ws.yaml` rather than REST `openapi_3.1.yaml`.

## Permissions

- `platform.terminal.connect`
