---
id: module-scheduler-technical-spec
cluster: novus-os
category: modules-modules-scheduler
order: 50
status: active
version: 1.0.0
title: Task Scheduler & Cron — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module scheduler.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/technical-spec.md
managed_by: sync_private_docs
---
# Task Scheduler & Cron — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `scheduler` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `automation` / `is_core=true` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Scheduler\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /scheduler`, `icon: calendar-clock`, `order: 16`, `label: sidebar.scheduler`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/scheduler/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/scheduler` (6 Go files, 14 mux routes — exact 14/14 parity with OpenAPI)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **14 paths**, **14 operations**

## 3. Declared Permissions

- `platform.scheduler.read`
- `platform.scheduler.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (6 files)

- `Controllers/SchedulerController.php`
- `Http/scheduler_controllers.php`
- `Providers/platform_scheduler.php`
- `Routes/api_scheduler.php`
- `Services/scheduler_services.php`
- `Services/Scheduler/CronManager.php`

### `src/Frontend/` (3 files)

- `Scheduler/routes.ts`
- `Scheduler/style.css`
- `Scheduler/views/SchedulerIndex.vue`

### `database/` (1 files)

- `migrations/0009_novus_os_scheduler_runtime_surface_pg18.sql`

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/scheduler/add` | POST /api/scheduler/add |
| `GET` | `/api/scheduler/history` | GET /api/scheduler/history |
| `GET` | `/api/scheduler/list` | GET /api/scheduler/list |
| `POST` | `/api/scheduler/preview` | POST /api/scheduler/preview |
| `POST` | `/api/scheduler/remove` | POST /api/scheduler/remove |
| `POST` | `/api/scheduler/run` | POST /api/scheduler/run |
| `POST` | `/api/scheduler/run-due` | POST /api/scheduler/run-due |
| `GET` | `/api/scheduler/script-hub` | GET /api/scheduler/script-hub |
| `POST` | `/api/scheduler/script/delete` | POST /api/scheduler/script/delete |
| `GET` | `/api/scheduler/script/read` | GET /api/scheduler/script/read |
| `POST` | `/api/scheduler/script/save` | POST /api/scheduler/script/save |
| `GET` | `/api/scheduler/types` | GET /api/scheduler/types |
| `POST` | `/api/scheduler/update` | POST /api/scheduler/update |
| `POST` | `/api/scheduler/validate` | POST /api/scheduler/validate |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/scheduler`.
