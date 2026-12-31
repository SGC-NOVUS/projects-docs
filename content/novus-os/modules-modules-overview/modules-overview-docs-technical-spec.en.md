---
id: module-overview-technical-spec
cluster: novus-os
category: modules-modules-overview
order: 50
status: active
version: 1.0.0
title: Overview & System Dashboard — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module overview.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/technical-spec.md
managed_by: sync_private_docs
---
# Overview & System Dashboard — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `overview` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `core` / `is_core=true` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Overview\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /dashboard`, `icon: layout-dashboard`, `order: 0`, `label: sidebar.overview`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/overview/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/dashboard` (4 Go files, 3 mux routes) + `internal/domains/runtime` (19 `/api/dashboard/*` routes)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **22 paths**, **22 operations**

## 3. Declared Permissions

- `platform.dashboard.read`

## 4. Verified Source File Inventory

### `src/Backend/` (9 files)

- `Controllers/DashboardController.php`
- `Providers/system_dashboard_http.php`
- `Providers/system_dashboard_services.php`
- `Routes/api_system_core.php`
- `Services/Dashboard/DashboardNodeContextService.php`
- `Services/Dashboard/DashboardNodesService.php`
- `Services/Dashboard/DashboardSummaryService.php`
- `Services/Dashboard/DashboardTasksFeedService.php`
- `Services/Dashboard/DashboardUpdateCheckService.php`

### `src/Frontend/` (6 files)

- `dashboard.js`
- `Overview/routes.ts`
- `Overview/style.css`
- `Overview/stores/overviewStore.ts`
- `Overview/views/DashboardPanelContent.html`
- `Overview/views/OverviewIndex.vue`

### `database/` (0 files)

*(none)*

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/dashboard/agent/clear-cache` | POST /api/dashboard/agent/clear-cache |
| `POST` | `/api/dashboard/agent/process-kill` | POST /api/dashboard/agent/process-kill |
| `POST` | `/api/dashboard/agent/system-reboot` | POST /api/dashboard/agent/system-reboot |
| `POST` | `/api/dashboard/agent/system-repair` | POST /api/dashboard/agent/system-repair |
| `GET` | `/api/dashboard/docker` | GET /api/dashboard/docker |
| `GET` | `/api/dashboard/docker-containers` | GET /api/dashboard/docker-containers |
| `POST` | `/api/dashboard/docker-containers/delete` | POST /api/dashboard/docker-containers/delete |
| `GET` | `/api/dashboard/docker-images` | GET /api/dashboard/docker-images |
| `POST` | `/api/dashboard/docker-images/delete` | POST /api/dashboard/docker-images/delete |
| `GET` | `/api/dashboard/docker-info` | GET /api/dashboard/docker-info |
| `POST` | `/api/dashboard/docker-prune` | POST /api/dashboard/docker-prune |
| `POST` | `/api/dashboard/drop-caches` | POST /api/dashboard/drop-caches |
| `GET` | `/api/dashboard/host` | GET /api/dashboard/host |
| `POST` | `/api/dashboard/install-docker` | POST /api/dashboard/install-docker |
| `GET` | `/api/dashboard/install-docker-status` | GET /api/dashboard/install-docker-status |
| `GET` | `/api/dashboard/node-context` | GET /api/dashboard/node-context |
| `GET` | `/api/dashboard/nodes` | GET /api/dashboard/nodes |
| `GET` | `/api/dashboard/notifications` | Read completed Scheduler and backup events |
| `GET` | `/api/dashboard/snapshot` | GET /api/dashboard/snapshot |
| `GET` | `/api/dashboard/summary` | GET /api/dashboard/summary |
| `GET` | `/api/dashboard/system/updates` | Check the latest published Go panel release |
| `GET` | `/api/dashboard/tasks` | List active Scheduler tasks and backup plans |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Version mismatch across `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`), and module `CHANGELOG.md` (`1.1.1`).
- Legacy PHP route file `src/Backend/Routes/api_system_core.php` is a broken pointer to removed `$projectRoot/app/Modules/SystemCore/Routes/...`.
