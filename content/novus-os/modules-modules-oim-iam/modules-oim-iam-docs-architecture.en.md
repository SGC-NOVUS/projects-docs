---
id: module-oim-iam-architecture
cluster: novus-os
category: modules-modules-oim-iam
order: 30
status: backend-only-in-modules
version: 1.0.0
title: OIM / IAM Access Governance — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module oim-iam.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/architecture.md
managed_by: sync_private_docs
---
# OIM / IAM Access Governance — Architecture

> **Status:** Active Go backend (`iam`) · Backend-only in `modules` tree · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/iam` (10 Go files, 16 mux routes)
- **Legacy PHP plugin manifest (`modules/oim-iam/module.json`):** declares provider `Novus\Modules\OimIam\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /iam`, `icon: fingerprint`, `order: 11`, `label: sidebar.oim`)
- **Dependencies:** `users` (>=1.0.0)

## Runtime Design Notes

- Core schema is seeded by `0004_novus_id_oim_pg18.sql` and `0014_novus_id_iam_vfs_baseline_pg18.sql` (7 seeded system roles: `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin`).
- `internal/domains/iam` implements `oim_cutover.go`, `vfs_path_authorizer.go`, and `permission_authorizer.go`.
- Runtime CLI check `novus-panel audit-oim-cutover` exits `3` if OIM policy cutover is blocked.
- Warning: `modules/modules/oim-iam/src/Backend/Modules/SecurityIAM/` is an over-broad legacy PHP dump that overlaps routes from `security`, `users`, `profile`, and `novus-id`.

## Environment Variables Affecting This Module

- No module-specific required environment variables.

## Source Tree Footprint (`modules/oim-iam/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 42 | Legacy PHP reference implementation |
| `src/Frontend/` | 1 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 2 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- `src/Frontend/Oim/style.css` is a 49-byte comment stub (no Vue components/views/routes inside this module directory).
- Legacy `src/Backend/Modules/SecurityIAM/` duplicates 85+ non-IAM routes across `auth`, `sso`, `security`, `users`, and `profile`.
