---
id: module-backups-architecture
cluster: novus-os
category: modules-modules-backups
order: 30
status: active
version: 1.1.0
title: Backups, Snapshots & Restore Drills — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module backups.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/architecture.md
managed_by: sync_private_docs
---
# Backups, Snapshots & Restore Drills — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/backups` (18 Go files, 33 mux routes) + `internal/domains/runtime` (`GET /api/backups/storages`)
- **Legacy PHP plugin manifest (`modules/backups/module.json`):** declares provider `Novus\Modules\Backups\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /backups`, `icon: archive`, `order: 9`, `label: sidebar.backups`)
- **Dependencies:** `files` (>=1.0.0)

## Runtime Design Notes

- Control-plane scheduling runs in `novus-panel` through three always-started workers: `backup_tick`, `retention_purge`, and `restore_drill_worker`.
- Execution on target nodes uses `novus-agent`'s outbound `panel_command_worker` advertising capability `backup.dispatch.durable.v1`.
- Artifacts are stored either in the local vault (`/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS`) or in configured remote cloud storage backends.
- Download URLs are signed with `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` and expire automatically.
- Global retention ceiling is governed by `BACKUPS_GLOBAL_RETENTION_DAYS`.

## Environment Variables Affecting This Module

- `BACKUPS_GLOBAL_RETENTION_DAYS`
- `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY`
- `NOVUS_BACKUP_STORAGE_PROVIDER`
- `NOVUS_BACKUP_STORAGE_BUCKET`

## Source Tree Footprint (`modules/backups/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 9 | Legacy PHP reference implementation |
| `src/Frontend/` | 4 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Release archive `releases/backups/1.1.0/` is missing its `.sig.json` signature file; re-sign before enabling `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- `registry/index.json` still lists version `1.0.0` while `module.json` on disk is `1.1.0`.
- Legacy PHP files under `src/Backend/` are superseded by `panel-core/core-go/internal/domains/backups`.
