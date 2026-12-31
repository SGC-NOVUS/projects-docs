---
id: module-monitoring-manual
cluster: novus-os
category: modules-modules-monitoring
order: 40
status: active
version: 1.0.0
title: Monitoring, Probes & Public Status Pages — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module monitoring.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/manual.md
managed_by: sync_private_docs
---
# Monitoring, Probes & Public Status Pages — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `monitoring` · **Version:** `1.0.0`

## 1. Overview

Schedules multi-protocol health probes (`http`, `tcp`, `ping`, `dns`, `a2s`) executed by paired `novus-agent` nodes, tracks probe history and telemetry series, serves public status pages and embeddable SVG/JS/iframe widgets, and coordinates optional WAN traffic billing cycles.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.monitoring.read`
- `platform.incident.manage` (for mutations/status pages)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.monitoring.read`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Create a target:** Open **Overview -> Monitoring -> Add Target**. Select probe kind (`http`, `tcp`, `ping`, `dns`, or `a2s`), target endpoint, interval, and timeout (`500–30,000 ms`).
2. **Configure assertions:** For `http`, set expected status (`2xx`, `200,204`), TLS verification, optional body substring/regex. For `tcp`, enable TLS or banner checks. For `dns`, set expected record type/value. For `a2s`, select `info`, `player`, or `rules`.
3. **Run an immediate test:** Trigger **Probe Now** (`/api/monitoring/probe`) and confirm `ok`, `latency_ms`, and `status_code`.
4. **Publish a status page (optional):** Configure public status page metadata and embed the returned `badge.svg` or `widget.js` snippet externally.

## 4. Environment & Runtime Controls

- `NOVUS_NETWORK_CYCLE_AGENT_IDS`
- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` (on agent, default `/`)

## 5. Active Control-Plane Endpoints (21 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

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

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `unsupported_kind` error | Target uses a kind outside `http`, `tcp`, `ping`, `dns`, `a2s` (note: `docker` is not supported by `panel_command_worker`). |
| ICMP `ping` probe fails on node | Confirm the `ping` binary is installed and ICMP capabilities/sysctl allow execution for `novus-agent`. |
| No telemetry history recorded | Verify `monitor_tick` is running (`journalctl -u novus-panel`) and the target agent is `online`. |
| WAN cycle graphs stay empty | Populate `NOVUS_NETWORK_CYCLE_AGENT_IDS` with the target node UUIDv7 IDs and restart `novus-panel`. |

## 7. Known Caveats

- `registry/index.json` has a stale `slots.sidebar.order: 2` collision with `ims` (on disk `ims` is `1` and `monitoring` is `2`).
- InfluxDB references in legacy PHP `InfluxTelemetryService.php` are obsolete — active Go monitoring stores data in PostgreSQL 18.

## 8. Related Guides

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
