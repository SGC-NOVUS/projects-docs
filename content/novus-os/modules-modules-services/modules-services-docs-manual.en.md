---
id: module-services-manual
cluster: novus-os
category: modules-modules-services
order: 40
status: active
version: 1.2.0
title: Services, Docker Game Servers, Nodes & Network Channels — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module services.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/manual.md
managed_by: sync_private_docs
---
# Services, Docker Game Servers, Nodes & Network Channels — User & Operator Manual

> **Status:** Active (Go control-plane · `matrices` API deferred v1.1) · **Module ID:** `services` · **Version:** `1.2.0`

## 1. Overview

Core workload orchestration module managing Docker game servers and service apps, paired `novus-agent` nodes (registration, health, OS lifecycle, GitHub release check & `UpdateAgent`), network channel pools/aliases, Steam GSLT/Workshop integrations, signed module registry, preserving reinstalls, cross-node transfers (disabled by default), and storage mounts. Note: the **Matrices Editor** (`/matrices`, `/api/matrices*`) is deferred v1.1.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.instances.read`
- `platform.instances.write`
- `platform.instances.admin`
- `platform.agents.read`
- `instance.{read,console,files.*,power.*,backups.*,settings.*,admin}`
- `platform.registry.{read,admin}` (`0029`, **no direct role grants seeded**)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.instances.read`
- `platform.instances.manage`
- `platform.nodes.read`
- `platform.nodes.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Pair a node:** Run `sudo novus-agent generate-pairing-token --ttl-minutes 15` on the remote node, open **Infrastructure -> Nodes -> Add Node**, enter `node2.domain.com:9443` + token, and confirm status becomes `online`.
2. **Create a server or service:** Open **Infrastructure -> Dockers -> Servers** (or **Services**), pick node/image/CPU/RAM/ports (`CheckPorts` / `AllocatePorts`), and deploy.
3. **Manage power & schedules:** Use Start/Stop/Restart/Kill or configure automated schedules (`instance_schedule_worker`).
4. **Upgrade an agent:** Open the node card, click **Check for Updates** (`SGC-NOVUS/agent`), verify compatibility, and click **Update Agent** (SHA-256 verified, `.bak` rollback copy saved).
5. **Allocate network channels:** Manage reusable IP/port pools, assign primary/reserve endpoints, and swap seamlessly without container rebuild.

## 4. Environment & Runtime Controls

- `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` (`true`)
- `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_LOCAL_AGENT_ID`
- `NOVUS_AGENT_TLS_CA`

## 5. Active Control-Plane Endpoints (101 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/client/servers` | GET /api/client/servers |
| `POST` | `/api/client/servers/files/pull` | POST /api/client/servers/files/pull |
| `POST` | `/api/client/servers/power` | POST /api/client/servers/power |
| `POST` | `/api/client/servers/settings/description` | POST /api/client/servers/settings/description |
| `POST` | `/api/client/servers/settings/docker-image` | POST /api/client/servers/settings/docker-image |
| `POST` | `/api/client/servers/settings/reinstall` | POST /api/client/servers/settings/reinstall |
| `POST` | `/api/client/servers/settings/rename` | POST /api/client/servers/settings/rename |
| `POST` | `/api/client/servers/settings/startup` | POST /api/client/servers/settings/startup |
| `GET` | `/api/client/servers/show` | GET /api/client/servers/show |
| `GET`, `POST` | `/api/instances` | *(see `openapi.yaml`)* |
| `GET` | `/api/instances/activity` | GET /api/instances/activity |
| `POST` | `/api/instances/adopt` | POST /api/instances/adopt |
| `POST` | `/api/instances/create` | Create a container on an Agent node |
| `POST` | `/api/instances/delete` | *(see `openapi.yaml`)* |
| `GET` | `/api/instances/discovery` | *(see `openapi.yaml`)* |
| `GET` | `/api/instances/jobs` | *(see `openapi.yaml`)* |
| `GET` | `/api/instances/map-icon` | GET /api/instances/map-icon |
| `POST` | `/api/instances/map-icon/upload` | POST /api/instances/map-icon/upload |
| `GET` | `/api/instances/mounts` | GET /api/instances/mounts |
| `POST` | `/api/instances/power` | POST /api/instances/power |
| `GET` | `/api/instances/preview` | *(see `openapi.yaml`)* |
| `GET` | `/api/instances/profile` | *(see `openapi.yaml`)* |
| `POST` | `/api/instances/profile/dependencies` | *(see `openapi.yaml`)* |
| `POST` | `/api/instances/profile/ports` | *(see `openapi.yaml`)* |
| `POST` | `/api/instances/profile/resources` | *(see `openapi.yaml`)* |
| `POST` | `/api/instances/profile/steam` | *(see `openapi.yaml`)* |
| `POST` | `/api/instances/provision` | *(see `openapi.yaml`)* |
| `GET` | `/api/instances/provision-log` | Read recorded container creation stages |
| `POST` | `/api/instances/rebuild-image` | POST /api/instances/rebuild-image |
| `POST` | `/api/instances/reinstall` | Queue a preserving container replacement |
| `GET` | `/api/instances/reinstall/status` | Read preserving reinstall status |
| `GET` | `/api/instances/schedules` | GET /api/instances/schedules |
| `POST` | `/api/instances/schedules/create` | POST /api/instances/schedules/create |
| `POST` | `/api/instances/schedules/delete` | POST /api/instances/schedules/delete |
| `POST` | `/api/instances/schedules/execute` | POST /api/instances/schedules/execute |
| `POST` | `/api/instances/schedules/update` | POST /api/instances/schedules/update |
| `GET` | `/api/instances/sftp-grants` | GET /api/instances/sftp-grants |
| `POST` | `/api/instances/sftp-grants/revoke` | POST /api/instances/sftp-grants/revoke |
| `POST` | `/api/instances/sftp-grants/upsert` | POST /api/instances/sftp-grants/upsert |
| `GET` | `/api/instances/show` | GET /api/instances/show |
| `POST` | `/api/instances/state` | POST /api/instances/state |
| `GET` | `/api/instances/stats` | GET /api/instances/stats |
| `GET` | `/api/instances/stream` | GET /api/instances/stream |
| `GET` | `/api/instances/subusers` | GET /api/instances/subusers |
| `POST` | `/api/instances/subusers/grant` | POST /api/instances/subusers/grant |
| `POST` | `/api/instances/subusers/revoke` | POST /api/instances/subusers/revoke |
| `POST` | `/api/instances/suspend` | POST /api/instances/suspend |
| `GET` | `/api/instances/transfers` | GET /api/instances/transfers |
| `POST` | `/api/instances/transfers/cancel` | POST /api/instances/transfers/cancel |
| `POST` | `/api/instances/transfers/handoff` | Switch, restore or activate a restricted instance transfer |
| `POST` | `/api/instances/transfers/initiate` | POST /api/instances/transfers/initiate |
| `POST` | `/api/instances/transfers/return` | Queue return of a stopped instance after a completed transfer |
| `GET` | `/api/instances/unbound-volumes` | GET /api/instances/unbound-volumes |
| `POST` | `/api/instances/unsuspend` | POST /api/instances/unsuspend |
| `POST` | `/api/instances/update` | POST /api/instances/update |
| `GET` | `/api/mounts` | GET /api/mounts |
| `POST` | `/api/mounts/create` | POST /api/mounts/create |
| `POST` | `/api/mounts/delete` | POST /api/mounts/delete |
| `POST` | `/api/mounts/update` | POST /api/mounts/update |
| `POST` | `/api/network-channels/assign` | POST /api/network-channels/assign |
| `POST` | `/api/network-channels/bulk-release` | POST /api/network-channels/bulk-release |
| `POST` | `/api/network-channels/create` | POST /api/network-channels/create |
| `POST` | `/api/network-channels/create-batch` | POST /api/network-channels/create-batch |
| `POST` | `/api/network-channels/delete` | POST /api/network-channels/delete |
| `GET` | `/api/network-channels/list` | GET /api/network-channels/list |
| `GET` | `/api/network-channels/node-summary` | GET /api/network-channels/node-summary |
| `GET` | `/api/network-channels/preview-allocation` | GET /api/network-channels/preview-allocation |
| `POST` | `/api/network-channels/swap` | POST /api/network-channels/swap |
| `POST` | `/api/network-channels/unbind` | POST /api/network-channels/unbind |
| `POST` | `/api/network-channels/update` | POST /api/network-channels/update |
| `GET`, `PUT` | `/api/nodes/{node_id}/network-quota` | GET /api/nodes/{node_id}/network-quota |
| `GET` | `/api/nodes/{node_id}/os-lifecycle` | GET /api/nodes/{node_id}/os-lifecycle |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/apply` | POST /api/nodes/{node_id}/os-lifecycle/apply |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/check` | POST /api/nodes/{node_id}/os-lifecycle/check |
| `GET` | `/api/nodes/{node_id}/os-lifecycle/maintenance` | GET /api/nodes/{node_id}/os-lifecycle/maintenance |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/maintenance/execute` | POST /api/nodes/{node_id}/os-lifecycle/maintenance/execute |
| `GET` | `/api/nodes/{node_id}/os-lifecycle/packages` | GET /api/nodes/{node_id}/os-lifecycle/packages |
| `PUT` | `/api/nodes/{node_id}/os-lifecycle/policy` | PUT /api/nodes/{node_id}/os-lifecycle/policy |
| `GET` | `/api/nodes/{node_id}/os-lifecycle/runtimes` | GET /api/nodes/{node_id}/os-lifecycle/runtimes |
| `GET`, `POST` | `/api/nodes/{node_id}/os-lifecycle/snapshots` | GET /api/nodes/{node_id}/os-lifecycle/snapshots |
| `DELETE` | `/api/nodes/{node_id}/os-lifecycle/snapshots/{uuid}` | DELETE /api/nodes/{node_id}/os-lifecycle/snapshots/{uuid} |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/snapshots/{uuid}/restore` | POST /api/nodes/{node_id}/os-lifecycle/snapshots/{uuid}/restore |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/upgrade` | POST /api/nodes/{node_id}/os-lifecycle/upgrade |
| `POST` | `/api/nodes/{node_id}/runtime/placement/federation/dispatch` | POST /api/nodes/{node_id}/runtime/placement/federation/dispatch |
| `POST` | `/api/nodes/{node_id}/runtime/placement/federation/dispatch-plan` | POST /api/nodes/{node_id}/runtime/placement/federation/dispatch-plan |
| `POST` | `/api/nodes/{node_id}/runtime/vm/create` | POST /api/nodes/{node_id}/runtime/vm/create |
| `POST` | `/api/nodes/{node_id}/runtime/vm/resize` | POST /api/nodes/{node_id}/runtime/vm/resize |
| `POST` | `/api/nodes/{node_id}/ubuntu-pro/attach` | POST /api/nodes/{node_id}/ubuntu-pro/attach |
| `POST` | `/api/nodes/{node_id}/ubuntu-pro/detach` | POST /api/nodes/{node_id}/ubuntu-pro/detach |
| `POST` | `/api/nodes/{node_id}/ubuntu-pro/toggle-service` | POST /api/nodes/{node_id}/ubuntu-pro/toggle-service |
| `GET` | `/api/registry/images` | GET /api/registry/images |
| `GET` | `/api/registry/images/latest` | GET /api/registry/images/latest |
| `POST` | `/api/registry/images/prune` | POST /api/registry/images/prune |
| `POST` | `/api/registry/images/push` | POST /api/registry/images/push |
| `POST` | `/api/registry/images/report` | POST /api/registry/images/report |
| `POST` | `/api/steam/gslt/create` | POST /api/steam/gslt/create |
| `POST` | `/api/steam/gslt/delete` | POST /api/steam/gslt/delete |
| `GET` | `/api/steam/gslt/list` | GET /api/steam/gslt/list |
| `POST` | `/api/steam/gslt/memo` | POST /api/steam/gslt/memo |
| `POST` | `/api/steam/gslt/regenerate` | POST /api/steam/gslt/regenerate |
| `GET` | `/api/steam/workshop/collections` | GET /api/steam/workshop/collections |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| Instance stuck in `reconciling` | Inspect `reinstall_worker` or `transfer_preparation_worker` logs (`journalctl -u novus-panel`) and `<dirname(state)>/reinstall-receipts` on the node. |
| Transfer fails to start | Verify all required `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (panel) and `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (agent) flags are explicitly set to `true` (default `false`). |
| `agent_contract_unavailable` | Check `systemctl status novus-agent`, NTP skew (`±15s`), mTLS CA (`NOVUS_AGENT_GRPC_CLIENT_CA`), and run `novus-grpc-probe`. |
| 404 on `/api/matrices*` | Expected in `0.12.1-dev` — Matrices Editor UI/API is deferred v1.1 (agent gRPC intent `matrix.deploy` remains active). |

## 7. Known Caveats

- Four-way version drift: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (signed `.sig.json` present).
- Matrices Editor (`src/Frontend/Matrices/`) is deferred v1.1 and excluded from `AppShell.vue` and OpenAPI 3.1.
- Duplicate nested wizard components exist under `src/Frontend/Services/components/components/`, and legacy PHP `src/Backend/Services/Runtime/` duplicates VFS/Scheduler files.

## 8. Related Guides

- `panel-core/docs/user/infrastructure-workflows.md`
- `panel-core/docs/operators/nodes-and-agent-updates.md`
- `agent-core/docs/PAIRING.md`
- `agent-core/docs/REFERENCE_RPC_AND_INTENTS.md`
