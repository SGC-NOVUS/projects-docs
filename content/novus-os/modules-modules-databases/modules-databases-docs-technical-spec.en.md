---
id: module-databases-technical-spec
cluster: novus-os
category: modules-modules-databases
order: 50
status: active
version: 1.0.0
title: Databases (PostgreSQL & MariaDB Management) — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module databases.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/technical-spec.md
managed_by: sync_private_docs
---
# Databases (PostgreSQL & MariaDB Management) — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `databases` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `infrastructure` / `is_core=false` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Databases\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `true` (`mariadb-server`, `postgresql-18`) |
| **UI Slot** | Sidebar (`route: /databases`, `icon: database`, `order: 7`, `label: sidebar.databases`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/databases/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/databases` (28 Go files, 19 mux routes) + `internal/domains/runtime` (4 `/api/instances/databases*` routes)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **23 paths**, **23 operations**

## 3. Declared Permissions

- `platform.databases.read`
- `platform.databases.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (13 files)

- `Controllers/DatabasesController.php`
- `Modules/Databases/Http/controllers.php`
- `Modules/Databases/Providers/database_core.php`
- `Modules/Databases/Providers/platform_databases.php`
- `Modules/Databases/Routes/api.php`
- `Modules/Databases/Services/runtime_services.php`
- `Services/Database/BlindIndexQueryBuilder.php`
- `Services/Database/ConnectionManager.php`
- `Services/Database/DatabaseHelper.php`
- `Services/Database/DatabaseManager.php`
- `Services/Database/DatabaseMigrationService.php`
- `Services/Database/DistributedDatabaseService.php`
- `Services/Database/EncryptsSensitiveData.php`

### `src/Frontend/` (4 files)

- `Databases/routes.ts`
- `Databases/style.css`
- `Databases/views/DatabasesIndex.vue`
- `Databases/views/GoDatabases.vue`

### `database/` (1 files)

- `migrations/0011_novus_os_databases_monitoring_runtime_surface_pg18.sql`

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/databases/create` | POST /api/databases/create |
| `POST` | `/api/databases/drop` | POST /api/databases/drop |
| `POST` | `/api/databases/export` | Export a client MariaDB schema to a node-local artifact |
| `POST` | `/api/databases/flush-privileges` | POST /api/databases/flush-privileges |
| `POST` | `/api/databases/grant` | POST /api/databases/grant |
| `GET` | `/api/databases/grants` | GET /api/databases/grants |
| `GET` | `/api/databases/list` | List client databases on a managed MariaDB node |
| `GET` | `/api/databases/mapping` | GET /api/databases/mapping |
| `POST` | `/api/databases/migration/preview` | POST /api/databases/migration/preview |
| `POST` | `/api/databases/migration/run` | POST /api/databases/migration/run |
| `GET` | `/api/databases/nodes` | List registered nodes for MariaDB inventory |
| `POST` | `/api/databases/restore/copy` | Restore a MariaDB export into a new schema on the selected node |
| `GET` | `/api/databases/restore/copy/status` | Read the caller's MariaDB restore operation |
| `POST` | `/api/databases/revoke` | POST /api/databases/revoke |
| `GET` | `/api/databases/tables` | GET /api/databases/tables |
| `GET` | `/api/databases/users` | GET /api/databases/users |
| `POST` | `/api/databases/users/create` | POST /api/databases/users/create |
| `POST` | `/api/databases/users/drop` | POST /api/databases/users/drop |
| `POST` | `/api/databases/users/password` | POST /api/databases/users/password |
| `GET` | `/api/instances/databases` | GET /api/instances/databases |
| `POST` | `/api/instances/databases/create` | POST /api/instances/databases/create |
| `POST` | `/api/instances/databases/delete` | POST /api/instances/databases/delete |
| `POST` | `/api/instances/databases/reset-password` | POST /api/instances/databases/reset-password |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Control-plane databases (`novus_os`, `novus_id`, `novus_sd`) are intentionally blocked from tenant database management UI/API.
- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/databases`.
