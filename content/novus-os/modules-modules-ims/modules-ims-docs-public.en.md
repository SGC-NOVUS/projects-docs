---
id: module-ims-public
cluster: novus-os
category: modules-modules-ims
order: 20
status: active
version: 1.0.0
title: IMS (Incident Management System) — Public Summary
description: Tracks infrastructure incidents, outages, maintenance windows, severity/SLA
  previews, incident lifecycle transitions, Telegram alert tests, and archival of
  closed `sd_ticke...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/public.en.md
managed_by: sync_private_docs
---
# IMS (Incident Management System)

- **Module ID:** `ims`
- **Status:** Active (Go control-plane)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 11 paths (11 operations)

## Summary

Tracks infrastructure incidents, outages, maintenance windows, severity/SLA previews, incident lifecycle transitions, Telegram alert tests, and archival of closed `sd_tickets` records in the isolated `novus_sd` PostgreSQL 18 database.

## Capabilities

- List, fetch, validate, create, update, close, and delete infrastructure incidents (`/api/ims/incidents*`).
- View aggregate incident statistics (`/api/ims/stats`) and SLA target previews (`/api/ims/sla/preview`).
- Test Telegram incident notifications (`/api/ims/telegram/test`).
- Archive aged closed Service Desk tickets (`/api/ims/service-desk/archive`).

## Current Limitations & Caveats

- `registry/index.json` is stale for `slots.sidebar.order` (`2` in registry vs `1` on disk).
- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/ims`.

## Permissions

- `platform.ims.read`
- `platform.ims.manage`
