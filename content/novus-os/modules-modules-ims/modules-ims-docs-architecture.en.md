---
id: module-ims-architecture
cluster: novus-os
category: modules-modules-ims
order: 30
status: active
version: 1.0.0
title: IMS (Incident Management System) — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module ims.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/architecture.md
managed_by: sync_private_docs
---
# IMS (Incident Management System) — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/ims` (6 Go files, 11 mux routes)
- **Legacy PHP plugin manifest (`modules/ims/module.json`):** declares provider `Novus\Modules\Ims\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /ims`, `icon: alert-triangle`, `order: 1`, `label: sidebar.ims`) *(registry stale: `order: 2`)*
- **Dependencies:** `novus-id` (>=1.0.0)

## Runtime Design Notes

- Persists records inside the dedicated `novus_sd` PostgreSQL 18 database (migration `0013_novus_sd_setup_surfaces_pg18.sql`).
- Always-started `sd_archiver` background worker inside `novus-panel` archives closed records older than `NOVUS_SD_ARCHIVE_MONTHS`.
- Also exposes `POST /api/ims/service-desk/archive` (`ArchiveClosedTickets`), moving closed `sd_tickets` and `sd_ticket_messages` into `sd_archive_*` tables — replacing the need for a separate Service Desk plugin runtime.
- UI route `/service-desk` in `panel-core` connects directly to the Go `ims` domain.

## Environment Variables Affecting This Module

- `NOVUS_SD_ARCHIVE_MONTHS`
- `NOVUS_SD_POSTGRES_DSN`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

## Source Tree Footprint (`modules/ims/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 6 | Legacy PHP reference implementation |
| `src/Frontend/` | 3 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 1 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- `registry/index.json` is stale for `slots.sidebar.order` (`2` in registry vs `1` on disk).
- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/ims`.
