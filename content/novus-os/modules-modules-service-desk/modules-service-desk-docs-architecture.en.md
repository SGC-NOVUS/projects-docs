---
id: module-service-desk-architecture
cluster: novus-os
category: modules-modules-service-desk
order: 30
status: stub
version: 1.0.0
title: Service Desk (User Support & Tickets) — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module service-desk.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/architecture.md
managed_by: sync_private_docs
---
# Service Desk (User Support & Tickets) — Architecture

> **Status:** Stub (no UI, no routes) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** None — only archival hook `POST /api/ims/service-desk/archive` exists inside `internal/domains/ims`
- **Legacy PHP plugin manifest (`modules/service-desk/module.json`):** declares provider `Novus\Modules\ServiceDesk\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /support`, `icon: life-buoy`, `order: 17`, `label: sidebar.service_desk`) *(registry stale: `order: 1`)*
- **Dependencies:** `novus-id` (>=1.0.0)

## Runtime Design Notes

- `src/Frontend/` is completely empty (0 files).
- `src/Backend/Services/IncidentService.php` delegates `openServerDown`/`resolveServerRecovered` to legacy PHP classes with no HTTP surface.
- `database/migrations/0001_novus_control_plane_pg18.sql` is a duplicate copy of the `users` migration.
- In `panel-core`, closed `sd_tickets` archival is handled by `POST /api/ims/service-desk/archive` (`internal/domains/ims`).

## Environment Variables Affecting This Module

- `NOVUS_SD_ARCHIVE_MONTHS` *(on `novus-panel` `ims` domain)*

## Source Tree Footprint (`modules/service-desk/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 1 | Legacy PHP reference implementation |
| `src/Frontend/` | 0 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 1 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Stub module: 0 frontend files, 0 controllers, 0 declared routes, 0 dedicated OpenAPI paths (`paths: {}`).
- `registry/index.json` `slots.sidebar.order` is stale (`1` vs `17` on disk).
