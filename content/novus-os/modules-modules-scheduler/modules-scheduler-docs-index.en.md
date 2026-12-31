---
id: module-scheduler-index
cluster: novus-os
category: modules-modules-scheduler
order: 10
status: active
version: 1.0.0
title: Task Scheduler & Cron
description: Manages recurring cron tasks and reusable Script Hub scripts across paired
  `novus-agent` nodes, complete with cron expression validation/preview, manual runs,
  due-run trigg...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/index.md
managed_by: sync_private_docs
---
# Task Scheduler & Cron

> **Status:** Active (Go control-plane) · **Module ID:** `scheduler` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Manages recurring cron tasks and reusable Script Hub scripts across paired `novus-agent` nodes, complete with cron expression validation/preview, manual runs, due-run triggers, and execution history logs.

## Key Capabilities

- List tasks and supported task types (`/list`, `/types`), validate and preview cron schedules (`/validate`, `/preview`).
- Add, update, and remove scheduled jobs (`/add`, `/update`, `/remove`).
- Trigger immediate or due runs (`/run`, `/run-due`) and inspect execution history (`/history`).
- Manage reusable scripts in Script Hub (`/script-hub`, `/script/read`, `/script/save`, `/script/delete`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 14 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (14 paths, 14 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/background-workers.md`
