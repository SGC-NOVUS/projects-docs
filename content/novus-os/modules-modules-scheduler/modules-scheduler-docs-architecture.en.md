---
id: module-scheduler-architecture
cluster: novus-os
category: modules-modules-scheduler
order: 30
status: active
version: 1.0.0
title: Task Scheduler & Cron — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module scheduler.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/architecture.md
managed_by: sync_private_docs
---
# Task Scheduler & Cron — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/scheduler` (6 Go files, 14 mux routes — exact 14/14 parity with OpenAPI)
- **Legacy PHP plugin manifest (`modules/scheduler/module.json`):** declares provider `Novus\Modules\Scheduler\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /scheduler`, `icon: calendar-clock`, `order: 16`, `label: sidebar.scheduler`)
- **Dependencies:** None

## Runtime Design Notes

- Backed by PostgreSQL 18 table schema from `0009_novus_os_scheduler_runtime_surface_pg18.sql`.
- Driven by the always-started `automatic_scheduler` background worker in `novus-panel` (license-gated via `VerifyLicense` when `NOVUS_LICENSE_ENFORCEMENT=on`).
- Dispatches task execution to target nodes via `novus-agent`'s outbound `panel_command_worker` (`scheduler.task.execute`).

## Environment Variables Affecting This Module

- `NOVUS_LICENSE_ENFORCEMENT`
- `NOVUS_AGENT_PANEL_URL` *(on `novus-agent`)*

## Source Tree Footprint (`modules/scheduler/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 6 | Legacy PHP reference implementation |
| `src/Frontend/` | 3 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 1 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/scheduler`.
