---
id: module-databases-architecture
cluster: novus-os
category: modules-modules-databases
order: 30
status: active
version: 1.0.0
title: Databases (PostgreSQL & MariaDB Management) — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module databases.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/architecture.md
managed_by: sync_private_docs
---
# Databases (PostgreSQL & MariaDB Management) — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/databases` (28 Go files, 19 mux routes) + `internal/domains/runtime` (4 `/api/instances/databases*` routes)
- **Legacy PHP plugin manifest (`modules/databases/module.json`):** declares provider `Novus\Modules\Databases\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /databases`, `icon: database`, `order: 7`, `label: sidebar.databases`)
- **Dependencies:** None

## Runtime Design Notes

- Strictly separates control-plane PostgreSQL 18 databases (`novus_os`, `novus_id`, `novus_sd`) from customer data-plane databases (`PAYLOAD_DB_*` is optional in clean PG-only installs).
- Write operations, SQL exports, and artifact restores execute on the target host via signed `novus-agent` `ExecuteWebsiteIntent` RPCs (`database.*`).
- `database.artifact.read` and `database.artifact.restore_copy` strictly require a verified **mTLS** peer certificate between `novus-panel` and `novus-agent`.
- Default Nginx reverse-proxy config grants a `620s` read timeout on `/api/databases/restore/copy` to support large database restores.
- Scoped access is supported via the seeded **`db_manager`** role (inherits `viewer`).

## Environment Variables Affecting This Module

- `PAYLOAD_DB_HOST` *(optional)*
- `PAYLOAD_DB_PORT` *(optional)*
- `PAYLOAD_DB_DATABASE` *(optional)*
- `PAYLOAD_DB_USERNAME` *(optional)*
- `PAYLOAD_DB_PASS_FILE` *(optional)*

## Source Tree Footprint (`modules/databases/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 13 | Legacy PHP reference implementation |
| `src/Frontend/` | 4 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 1 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Control-plane databases (`novus_os`, `novus_id`, `novus_sd`) are intentionally blocked from tenant database management UI/API.
- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/databases`.
