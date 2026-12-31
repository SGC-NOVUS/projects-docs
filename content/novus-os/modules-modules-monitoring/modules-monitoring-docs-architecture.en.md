---
id: module-monitoring-architecture
cluster: novus-os
category: modules-modules-monitoring
order: 30
status: active
version: 1.0.0
title: Monitoring, Probes & Public Status Pages — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module monitoring.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/architecture.md
managed_by: sync_private_docs
---
# Monitoring, Probes & Public Status Pages — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/monitoring` (9 Go files, 19 mux routes) + `internal/domains/runtime` (`phase11_maps.go`: `/api/maps/thumb/`, `/cache/map_thumbs/`)
- **Legacy PHP plugin manifest (`modules/monitoring/module.json`):** declares provider `Novus\Modules\Monitoring\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /monitoring`, `icon: activity`, `order: 2`, `label: sidebar.monitoring`)
- **Dependencies:** None

## Runtime Design Notes

- The always-started `monitor_tick` worker in `novus-panel` dispatches probes to `novus-agent` via `panel_command_worker` (`monitoring.probe.execute`) or signed HTTP probe endpoints.
- Valid probe kinds are strictly `http`, `tcp`, `ping`, `dns`, and `a2s`. Unsupported kinds (such as `docker`) return `unsupported_kind`.
- Probe timeouts are clamped to `500–30,000 ms`.
- When `NOVUS_NETWORK_CYCLE_AGENT_IDS` is populated, `runNetworkCycles` pulls WAN traffic deltas from `novus-agent`.
- Public status pages expose unauthenticated widget endpoints under `/api/v1/public/monitoring/{page_uuid}*`.

## Environment Variables Affecting This Module

- `NOVUS_NETWORK_CYCLE_AGENT_IDS`
- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` (on agent, default `/`)

## Source Tree Footprint (`modules/monitoring/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 18 | Legacy PHP reference implementation |
| `src/Frontend/` | 3 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- `registry/index.json` has a stale `slots.sidebar.order: 2` collision with `ims` (on disk `ims` is `1` and `monitoring` is `2`).
- InfluxDB references in legacy PHP `InfluxTelemetryService.php` are obsolete — active Go monitoring stores data in PostgreSQL 18.
