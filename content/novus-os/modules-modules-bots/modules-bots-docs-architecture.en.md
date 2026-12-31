---
id: module-bots-architecture
cluster: novus-os
category: modules-modules-bots
order: 30
status: deferred-v1.1
version: 1.0.0
title: Telegram Bots Platform — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module bots.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/architecture.md
managed_by: sync_private_docs
---
# Telegram Bots Platform — Architecture

> **Status:** Deferred v1.1 (fail-closed in Go) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** None — intentionally absent in `panel-core` Go runtime
- **Legacy PHP plugin manifest (`modules/bots/module.json`):** declares provider `Novus\Modules\Bots\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /bots`, `icon: bot`, `order: 6`, `label: sidebar.bots`)
- **Dependencies:** None

## Runtime Design Notes

- `panel-core/core-go/cmd/audit-go-openapi` explicitly blocks `/api/bots/telegram/` as deferred v1.1.
- `runtime/delivery/http/handlers_test.go` explicitly skips bot route activation (`"Bots routes are fail-closed until a typed Agent contract exists"`).
- `AppShell.vue` hides the Bots navigation entry from the active sidebar.
- Legacy PHP route file (`src/Backend/Routes/api_bots.php`) defines 15 planned endpoints covering bot config, commands, webhooks, Stars payments, updates, and raw API calls.

## Environment Variables Affecting This Module

- `TELEGRAM_BOT_TOKEN` *(platform alerts only)*
- `TELEGRAM_CHAT_ID` *(platform alerts only)*
- `NOVUS_TELEGRAM_CALLBACK_TOKEN` *(callback verification)*

## Source Tree Footprint (`modules/bots/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 4 | Legacy PHP reference implementation |
| `src/Frontend/` | 9 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Deferred v1.1 — zero active Go routes and zero OpenAPI 3.1 paths (`paths: {}`).
- Unused legacy `grammy` dependency remains in `panel-core/package.json` during cleanup.
- Legacy PHP files in `src/Backend/` are reference-only and not executed by `novus-panel`.
