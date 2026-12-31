---
id: module-overview-architecture
cluster: novus-os
category: modules-modules-overview
order: 30
status: active
version: 1.0.0
title: Overview & System Dashboard — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module overview.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/architecture.md
managed_by: sync_private_docs
---
# Overview & System Dashboard — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/dashboard` (4 Go files, 3 mux routes) + `internal/domains/runtime` (19 `/api/dashboard/*` routes)
- **Legacy PHP plugin manifest (`modules/overview/module.json`):** declares provider `Novus\Modules\Overview\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /dashboard`, `icon: layout-dashboard`, `order: 0`, `label: sidebar.overview`)
- **Dependencies:** None

## Runtime Design Notes

- Core summary endpoints (`/api/dashboard/{summary,nodes,snapshot}`) reside in `internal/domains/dashboard`.
- Host actions and telemetry feeds (`/api/dashboard/{agent/*,docker*,drop-caches,host,install-docker*,node-context,notifications,system/updates,tasks}`) reside in `internal/domains/runtime`.
- Real-time dashboard widgets inside the Vue shell rely on lightweight Alpine.js bindings (`DashboardPanelContent.html` / `OverviewIndex.vue`).

## Environment Variables Affecting This Module

- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` *(on `novus-agent`, default `/`)*

## Source Tree Footprint (`modules/overview/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 9 | Legacy PHP reference implementation |
| `src/Frontend/` | 6 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Version mismatch across `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`), and module `CHANGELOG.md` (`1.1.1`).
- Legacy PHP route file `src/Backend/Routes/api_system_core.php` is a broken pointer to removed `$projectRoot/app/Modules/SystemCore/Routes/...`.
