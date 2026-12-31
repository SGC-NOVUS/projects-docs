---
id: module-services-architecture
cluster: novus-os
category: modules-modules-services
order: 30
status: active
version: 1.2.0
title: Services, Docker Game Servers, Nodes & Network Channels — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module services.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/architecture.md
managed_by: sync_private_docs
---
# Services, Docker Game Servers, Nodes & Network Channels — Architecture

> **Status:** Active (Go control-plane · `matrices` API deferred v1.1) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/instances` (41 Go files, 33 mux routes) + `internal/domains/networkchannels` (4 Go files, 11 mux routes) + `internal/domains/runtime` (`nodes`, `client/servers`, `registry`, `steam`, `mounts`, extra `instances` routes)
- **Legacy PHP plugin manifest (`modules/services/module.json`):** declares provider `Novus\Modules\Services\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /services`, `icon: server`, `order: 3`, `label: sidebar.services`)
- **Dependencies:** `files` (>=1.0.0)

## Runtime Design Notes

- Persistent workload volumes live on nodes under `/var/lib/novus/volumes/{games,service,web}`.
- Always-started `panel-core` workers: `reinstall_worker`, `instance_schedule_worker`, `agent_healthcheck_tick`, `install_monitor_tick`, `instance_cleanup_tick`, and `console_logs_rotate_tick`.
- Preserving reinstall is **enabled by default** (`NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED=true`). Cross-node transfer flags (all 8 `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` + panel `NOVUS_INSTANCE_TRANSFER_*_ENABLED`) default to **`false`**.
- Node pairing uses one-time `npair_<uuidv7>_<b64>` tokens (`novus-agent generate-pairing-token --ttl-minutes 15`) and ECDSA P-256 mTLS.
- Matrix deployment intent **`matrix.deploy`** works on signed gRPC `ExecuteWebsiteIntent`, even though the Panel UI Matrices Editor (`/api/matrices*`) is deferred v1.1.

## Environment Variables Affecting This Module

- `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` (`true`)
- `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_LOCAL_AGENT_ID`
- `NOVUS_AGENT_TLS_CA`

## Source Tree Footprint (`modules/services/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 87 | Legacy PHP reference implementation |
| `src/Frontend/` | 156 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 4 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Four-way version drift: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (signed `.sig.json` present).
- Matrices Editor (`src/Frontend/Matrices/`) is deferred v1.1 and excluded from `AppShell.vue` and OpenAPI 3.1.
- Duplicate nested wizard components exist under `src/Frontend/Services/components/components/`, and legacy PHP `src/Backend/Services/Runtime/` duplicates VFS/Scheduler files.
