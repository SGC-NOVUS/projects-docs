---
id: module-overview-public
cluster: novus-os
category: modules-modules-overview
order: 20
status: active
version: 1.0.0
title: Overview & System Dashboard — Public Summary
description: Primary landing dashboard displaying selected node health, CPU/RAM/disk
  telemetry, running container/website counts, notifications, tasks feed, OS update
  checks, Docker ins...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/public.en.md
managed_by: sync_private_docs
---
# Overview & System Dashboard

- **Module ID:** `overview`
- **Status:** Active (Go control-plane)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 22 paths (22 operations)

## Summary

Primary landing dashboard displaying selected node health, CPU/RAM/disk telemetry, running container/website counts, notifications, tasks feed, OS update checks, Docker install helpers, and guarded host maintenance actions.

## Capabilities

- View summary KPIs, node list, snapshot telemetry, active tasks feed, notifications, and available system updates.
- Inspect node-scoped Docker status and host details for the currently selected node (`sgc.selected_node`).
- Execute guarded host operations (where authorized): clear cache, drop caches, kill process, reboot, repair agent, or install Docker.

## Current Limitations & Caveats

- Version mismatch across `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`), and module `CHANGELOG.md` (`1.1.1`).
- Legacy PHP route file `src/Backend/Routes/api_system_core.php` is a broken pointer to removed `$projectRoot/app/Modules/SystemCore/Routes/...`.

## Permissions

- `platform.dashboard.read`
