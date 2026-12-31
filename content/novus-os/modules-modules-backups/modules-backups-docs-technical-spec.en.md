---
id: module-backups-technical-spec
cluster: novus-os
category: modules-modules-backups
order: 50
status: active
version: 1.1.0
title: Backups, Snapshots & Restore Drills — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module backups.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/technical-spec.md
managed_by: sync_private_docs
---
# Backups, Snapshots & Restore Drills — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `backups` |
| **Version (`module.json` on disk)** | `1.1.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `core` / `is_core=true` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Backups\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /backups`, `icon: archive`, `order: 9`, `label: sidebar.backups`) |
| **Dependencies** | `files` (>=1.0.0) |
| **Release Artifacts (`releases/backups/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, NO-sig) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/backups` (18 Go files, 33 mux routes) + `internal/domains/runtime` (`GET /api/backups/storages`)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **34 paths**, **36 operations**

## 3. Declared Permissions

- `platform.backups.read`
- `platform.backups.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (9 files)

- `Controllers/BackupsController.php`
- `Routes/api_backups.php`
- `Services/Backups/AgentBackupService.php`
- `Services/Backups/BackupPlanService.php`
- `Services/Backups/BackupRuntimeService.php`
- `Services/Backups/BackupsService.php`
- `Services/Backups/DriveUploader.php`
- `Services/Backups/InstanceBackupEnhancementService.php`
- `Services/Backups/SudoBackups.php`

### `src/Frontend/` (4 files)

- `Backups/routes.ts`
- `Backups/style.css`
- `Backups/views/BackupsIndex.vue`
- `Backups/views/GoRestoreDrill.vue`

### `database/` (0 files)

*(none)*

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/backup-plans` | GET /api/backup-plans |
| `POST` | `/api/backup-plans/create` | POST /api/backup-plans/create |
| `POST` | `/api/backup-plans/delete` | POST /api/backup-plans/delete |
| `GET` | `/api/backup-plans/get` | GET /api/backup-plans/get |
| `POST` | `/api/backup-plans/run` | POST /api/backup-plans/run |
| `POST` | `/api/backup-plans/run/queue` | POST /api/backup-plans/run/queue |
| `POST` | `/api/backup-plans/update` | POST /api/backup-plans/update |
| `GET` | `/api/backups` | GET /api/backups |
| `POST` | `/api/backups/artifacts/{artifact_id}/restore-drill` | Verify a catalogued ZK2 archive in an isolated workspace |
| `POST`, `GET` | `/api/backups/artifacts/{artifact_id}/webroot-copy` | Restore website files in a separate node-local directory |
| `POST` | `/api/backups/db` | POST /api/backups/db |
| `POST` | `/api/backups/db/queue` | POST /api/backups/db/queue |
| `POST` | `/api/backups/delete` | POST /api/backups/delete |
| `GET` | `/api/backups/delivery-runs` | List recent persistent backup runs |
| `POST` | `/api/backups/dispatch` | POST /api/backups/dispatch |
| `GET` | `/api/backups/download` | GET /api/backups/download |
| `GET`, `POST` | `/api/backups/instance` | GET /api/backups/instance |
| `GET` | `/api/backups/instance/download-url` | GET /api/backups/instance/download-url |
| `POST` | `/api/backups/instance/lock` | POST /api/backups/instance/lock |
| `POST` | `/api/backups/instance/restore` | POST /api/backups/instance/restore |
| `POST` | `/api/backups/instance/unlock` | POST /api/backups/instance/unlock |
| `GET` | `/api/backups/restore-drills/{operation_id}` | Read a ZK2 verification operation |
| `POST` | `/api/backups/restore/db` | POST /api/backups/restore/db |
| `POST` | `/api/backups/restore/site` | POST /api/backups/restore/site |
| `POST` | `/api/backups/site` | POST /api/backups/site |
| `POST` | `/api/backups/site/queue` | POST /api/backups/site/queue |
| `GET` | `/api/backups/storages` | GET /api/backups/storages |
| `POST` | `/api/backups/storages/clean` | POST /api/backups/storages/clean |
| `POST` | `/api/backups/storages/create` | POST /api/backups/storages/create |
| `POST` | `/api/backups/storages/delete` | POST /api/backups/storages/delete |
| `POST` | `/api/backups/storages/oauth-init` | POST /api/backups/storages/oauth-init |
| `POST` | `/api/backups/storages/probe` | POST /api/backups/storages/probe |
| `POST` | `/api/backups/storages/ssh-keygen` | POST /api/backups/storages/ssh-keygen |
| `POST` | `/api/backups/storages/update` | POST /api/backups/storages/update |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Release archive `releases/backups/1.1.0/` is missing its `.sig.json` signature file; re-sign before enabling `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- `registry/index.json` still lists version `1.0.0` while `module.json` on disk is `1.1.0`.
- Legacy PHP files under `src/Backend/` are superseded by `panel-core/core-go/internal/domains/backups`.
