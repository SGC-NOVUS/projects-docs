---
id: module-monitoring-technical-spec
cluster: novus-os
category: modules-modules-monitoring
order: 50
status: active
version: 1.0.0
title: Monitoring, Probes & Public Status Pages — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module monitoring.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/technical-spec.md
managed_by: sync_private_docs
---
# Monitoring, Probes & Public Status Pages — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `monitoring` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `operations` / `is_core=false` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Monitoring\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /monitoring`, `icon: activity`, `order: 2`, `label: sidebar.monitoring`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/monitoring/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/monitoring` (9 Go files, 19 mux routes) + `internal/domains/runtime` (`phase11_maps.go`: `/api/maps/thumb/`, `/cache/map_thumbs/`)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **21 paths**, **21 operations**

## 3. Declared Permissions

- `platform.monitoring.read`

## 4. Verified Source File Inventory

### `src/Backend/` (18 files)

- `Modules/MonitoringTelemetry/Http/controllers.php`
- `Modules/MonitoringTelemetry/Providers/platform_monitoring.php`
- `Modules/MonitoringTelemetry/Routes/api.php`
- `Modules/MonitoringTelemetry/Services/runtime_services.php`
- `Services/Monitoring/A2sQueryService.php`
- `Services/Monitoring/InfluxTelemetryService.php`
- `Services/Monitoring/MonitoringAutoEnrollmentService.php`
- `Services/Monitoring/MonitoringEntityTargetRegistry.php`
- `Services/Monitoring/MonitoringIncidentAiService.php`
- `Services/Monitoring/MonitoringProbeRunner.php`
- `Services/Monitoring/MonitoringRuntimeStateReducer.php`
- `Services/Monitoring/MonitoringService.php`
- `Services/Monitoring/MonitoringSnapshotCacheService.php`
- `Services/Monitoring/MonitoringStatusReducer.php`
- `Services/Monitoring/PublicStatusPageService.php`
- `Services/System/DemoSandboxService.php`
- `Services/System/HostMonitor.php`
- `Services/System/NginxTempHealthService.php`

### `src/Frontend/` (3 files)

- `Monitoring/routes.ts`
- `Monitoring/style.css`
- `Monitoring/views/MonitoringIndex.vue`

### `database/` (0 files)

*(none)*

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/maps/thumb/{map}` | GET /api/maps/thumb/{map} |
| `GET` | `/api/monitoring/history` | GET /api/monitoring/history |
| `POST` | `/api/monitoring/probe` | POST /api/monitoring/probe |
| `GET` | `/api/monitoring/public-page/default` | GET /api/monitoring/public-page/default |
| `GET` | `/api/monitoring/status-pages` | GET /api/monitoring/status-pages |
| `POST` | `/api/monitoring/status-pages/incidents/ai-report` | POST /api/monitoring/status-pages/incidents/ai-report |
| `POST` | `/api/monitoring/status-pages/incidents/publish` | POST /api/monitoring/status-pages/incidents/publish |
| `POST` | `/api/monitoring/status-pages/save` | POST /api/monitoring/status-pages/save |
| `GET` | `/api/monitoring/target` | GET /api/monitoring/target |
| `GET` | `/api/monitoring/targets` | GET /api/monitoring/targets |
| `POST` | `/api/monitoring/targets/create` | POST /api/monitoring/targets/create |
| `POST` | `/api/monitoring/targets/delete` | POST /api/monitoring/targets/delete |
| `POST` | `/api/monitoring/targets/update` | POST /api/monitoring/targets/update |
| `GET` | `/api/monitoring/telemetry/series` | GET /api/monitoring/telemetry/series |
| `POST` | `/api/monitoring/tick` | POST /api/monitoring/tick |
| `GET` | `/api/v1/public/monitoring/{page_uuid}` | Get public monitoring status page payload |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget.js` | Get web component script for status widget embedding |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/badge.svg` | Render embeddable monitoring status badge (SVG) |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/frame` | Render iframe-friendly monitoring widget shell |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/summary` | Get embeddable monitoring widget summary payload |
| `GET` | `/cache/map_thumbs/{map}` | GET /cache/map_thumbs/{map} |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- `registry/index.json` has a stale `slots.sidebar.order: 2` collision with `ims` (on disk `ims` is `1` and `monitoring` is `2`).
- InfluxDB references in legacy PHP `InfluxTelemetryService.php` are obsolete — active Go monitoring stores data in PostgreSQL 18.
