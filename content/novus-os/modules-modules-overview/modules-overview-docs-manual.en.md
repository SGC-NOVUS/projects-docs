---
id: module-overview-manual
cluster: novus-os
category: modules-modules-overview
order: 40
status: active
version: 1.0.0
title: Overview & System Dashboard — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module overview.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/manual.md
managed_by: sync_private_docs
---
# Overview & System Dashboard — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `overview` · **Version:** `1.0.0`

## 1. Overview

Primary landing dashboard displaying selected node health, CPU/RAM/disk telemetry, running container/website counts, notifications, tasks feed, OS update checks, Docker install helpers, and guarded host maintenance actions.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `access.dashboard.view`
- `platform.dashboard.view`

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.dashboard.read`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Pick node context:** Use the top utility bar Node Selector to switch between local and paired remote nodes.
2. **Review KPIs & alerts:** Inspect CPU, RAM, disk usage (default mount `/`), running vs stopped instances, and unread notifications.
3. **Triage updates/issues:** Follow quick links to **Nodes**, **Monitoring**, or **Backups** if any card reports warnings or offline state.

## 4. Environment & Runtime Controls

- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` *(on `novus-agent`, default `/`)*

## 5. Active Control-Plane Endpoints (22 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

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

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| Dashboard shows node offline | Confirm `novus-agent.service` is running on the node, check TCP `9443`, NTP skew (`±15s`), and inspect **Infrastructure -> Nodes**. |
| Version drift in `modules` repo | `modules/CHANGELOG.md` lists `1.1.0`, module `CHANGELOG.md` lists `1.1.1`, while `module.json` and `registry/index.json` list `1.0.0`. |

## 7. Known Caveats

- Version mismatch across `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`), and module `CHANGELOG.md` (`1.1.1`).
- Legacy PHP route file `src/Backend/Routes/api_system_core.php` is a broken pointer to removed `$projectRoot/app/Modules/SystemCore/Routes/...`.

## 8. Related Guides

- `panel-core/docs/user/overview-monitoring-ims.md`
