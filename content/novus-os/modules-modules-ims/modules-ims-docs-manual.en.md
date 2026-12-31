---
id: module-ims-manual
cluster: novus-os
category: modules-modules-ims
order: 40
status: active
version: 1.0.0
title: IMS (Incident Management System) — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module ims.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/manual.md
managed_by: sync_private_docs
---
# IMS (Incident Management System) — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `ims` · **Version:** `1.0.0`

## 1. Overview

Tracks infrastructure incidents, outages, maintenance windows, severity/SLA previews, incident lifecycle transitions, Telegram alert tests, and archival of closed `sd_tickets` records in the isolated `novus_sd` PostgreSQL 18 database.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.incident.manage` (`admin`, `operator` direct; inherited upward)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.ims.read`
- `platform.ims.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Review active incidents:** Open **Overview -> IMS / Service Desk** (`/service-desk`) to inspect active alerts, severities, and affected nodes/services.
2. **Open an incident:** Provide title, severity, impacted service/node scope, start time, and initial diagnostics; validate SLA preview before publishing.
3. **Coordinate updates & close:** Append status updates during mitigation and close the incident with root-cause summary once service stability is confirmed.
4. **Verify archival:** Confirm `sd_archiver` logs clean runs and tune `NOVUS_SD_ARCHIVE_MONTHS` according to retention policy.

## 4. Environment & Runtime Controls

- `NOVUS_SD_ARCHIVE_MONTHS`
- `NOVUS_SD_POSTGRES_DSN`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

## 5. Active Control-Plane Endpoints (11 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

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

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| Incident list fails to load | Verify the `novus_sd` database exists, migrations including `0013` are applied, and `NOVUS_SD_POSTGRES_DSN` / role grants are valid. |
| Telegram test fails | Verify `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` under **Settings -> Integrations** and confirm outbound HTTPS access. |
| Stale `slots.sidebar.order` collision | `registry/index.json` still records `order: 2` (colliding with `monitoring`), while `module.json` on disk is already fixed to `order: 1`. |

## 7. Known Caveats

- `registry/index.json` is stale for `slots.sidebar.order` (`2` in registry vs `1` on disk).
- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/ims`.

## 8. Related Guides

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `panel-core/docs/reference/database-migrations.md`
