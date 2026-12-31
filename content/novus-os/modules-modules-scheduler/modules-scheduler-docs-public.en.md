---
id: module-scheduler-public
cluster: novus-os
category: modules-modules-scheduler
order: 20
status: active
version: 1.0.0
title: Task Scheduler & Cron — Public Summary
description: Manages recurring cron tasks and reusable Script Hub scripts across paired
  `novus-agent` nodes, complete with cron expression validation/preview, manual runs,
  due-run trigg...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/public.en.md
managed_by: sync_private_docs
---
# Task Scheduler & Cron

- **Module ID:** `scheduler`
- **Status:** Active (Go control-plane)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 14 paths (14 operations)

## Summary

Manages recurring cron tasks and reusable Script Hub scripts across paired `novus-agent` nodes, complete with cron expression validation/preview, manual runs, due-run triggers, and execution history logs.

## Capabilities

- List tasks and supported task types (`/list`, `/types`), validate and preview cron schedules (`/validate`, `/preview`).
- Add, update, and remove scheduled jobs (`/add`, `/update`, `/remove`).
- Trigger immediate or due runs (`/run`, `/run-due`) and inspect execution history (`/history`).
- Manage reusable scripts in Script Hub (`/script-hub`, `/script/read`, `/script/save`, `/script/delete`).

## Current Limitations & Caveats

- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/scheduler`.

## Permissions

- `platform.scheduler.read`
- `platform.scheduler.manage`
