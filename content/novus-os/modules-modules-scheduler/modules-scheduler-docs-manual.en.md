---
id: module-scheduler-manual
cluster: novus-os
category: modules-modules-scheduler
order: 40
status: active
version: 1.0.0
title: Task Scheduler & Cron — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module scheduler.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/manual.md
managed_by: sync_private_docs
---
# Task Scheduler & Cron — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `scheduler` · **Version:** `1.0.0`

## 1. Overview

Manages recurring cron tasks and reusable Script Hub scripts across paired `novus-agent` nodes, complete with cron expression validation/preview, manual runs, due-run triggers, and execution history logs.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.settings.manage` (shared with `settings` in `allowedPanelModules`)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.scheduler.read`
- `platform.scheduler.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Create a script (optional):** Open **System -> Scheduler -> Script Hub** to store reusable maintenance scripts.
2. **Define a schedule:** Click **Add Task**, pick target node, task type, cron expression (verify next fire times via **Preview**), and parameters.
3. **Dry test:** Run **Run Now** (`/api/scheduler/run`) and confirm execution completes with exit code `0` inside **History**.

## 4. Environment & Runtime Controls

- `NOVUS_LICENSE_ENFORCEMENT`
- `NOVUS_AGENT_PANEL_URL` *(on `novus-agent`)*

## 5. Active Control-Plane Endpoints (14 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/scheduler/add` | POST /api/scheduler/add |
| `GET` | `/api/scheduler/history` | GET /api/scheduler/history |
| `GET` | `/api/scheduler/list` | GET /api/scheduler/list |
| `POST` | `/api/scheduler/preview` | POST /api/scheduler/preview |
| `POST` | `/api/scheduler/remove` | POST /api/scheduler/remove |
| `POST` | `/api/scheduler/run` | POST /api/scheduler/run |
| `POST` | `/api/scheduler/run-due` | POST /api/scheduler/run-due |
| `GET` | `/api/scheduler/script-hub` | GET /api/scheduler/script-hub |
| `POST` | `/api/scheduler/script/delete` | POST /api/scheduler/script/delete |
| `GET` | `/api/scheduler/script/read` | GET /api/scheduler/script/read |
| `POST` | `/api/scheduler/script/save` | POST /api/scheduler/script/save |
| `GET` | `/api/scheduler/types` | GET /api/scheduler/types |
| `POST` | `/api/scheduler/update` | POST /api/scheduler/update |
| `POST` | `/api/scheduler/validate` | POST /api/scheduler/validate |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `scheduler_agent_contract_missing` | Ensure `NOVUS_AGENT_PANEL_URL` and shared secret/token are configured on the target `novus-agent` so `panel_command_worker` connects and advertises `scheduler.task.execute`. |
| Task skipped when license enforcement is `on` | Verify a valid Ed25519 license token is installed (`NOVUS_PANEL_LICENSE_TOKEN_FILE`). Default `NOVUS_LICENSE_ENFORCEMENT` is `off`. |

## 7. Known Caveats

- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/scheduler`.

## 8. Related Guides

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/background-workers.md`
