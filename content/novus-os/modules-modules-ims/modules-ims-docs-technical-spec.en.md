---
id: module-ims-technical-spec
cluster: novus-os
category: modules-modules-ims
order: 50
status: active
version: 1.0.0
title: IMS (Incident Management System) — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module ims.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/technical-spec.md
managed_by: sync_private_docs
---
# IMS (Incident Management System) — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `ims` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `operations` / `is_core=false` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Ims\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /ims`, `icon: alert-triangle`, `order: 1`, `label: sidebar.ims`) *(registry stale: `order: 2`)* |
| **Dependencies** | `novus-id` (>=1.0.0) |
| **Release Artifacts (`releases/ims/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/ims` (6 Go files, 11 mux routes)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **11 paths**, **11 operations**

## 3. Declared Permissions

- `platform.ims.read`
- `platform.ims.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (6 files)

- `Controllers/IncidentsController.php`
- `Http/ims_controllers.php`
- `Providers/platform_ims.php`
- `Routes/api_ims.php`
- `Services/ims_services.php`
- `Services/Ims/IncidentService.php`

### `src/Frontend/` (3 files)

- `Ims/routes.ts`
- `Ims/style.css`
- `Ims/views/ImsIndex.vue`

### `database/` (1 files)

- `migrations/0013_novus_sd_setup_surfaces_pg18.sql`

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/ims/incidents` | GET /api/ims/incidents |
| `POST` | `/api/ims/incidents/close` | POST /api/ims/incidents/close |
| `POST` | `/api/ims/incidents/create` | POST /api/ims/incidents/create |
| `POST` | `/api/ims/incidents/delete` | POST /api/ims/incidents/delete |
| `GET` | `/api/ims/incidents/get` | GET /api/ims/incidents/get |
| `POST` | `/api/ims/incidents/update` | POST /api/ims/incidents/update |
| `POST` | `/api/ims/incidents/validate` | POST /api/ims/incidents/validate |
| `POST` | `/api/ims/service-desk/archive` | POST /api/ims/service-desk/archive |
| `GET` | `/api/ims/sla/preview` | GET /api/ims/sla/preview |
| `GET` | `/api/ims/stats` | GET /api/ims/stats |
| `POST` | `/api/ims/telegram/test` | POST /api/ims/telegram/test |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- `registry/index.json` is stale for `slots.sidebar.order` (`2` in registry vs `1` on disk).
- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/ims`.
