---
id: module-service-desk-public
cluster: novus-os
category: modules-modules-service-desk
order: 20
status: stub
version: 1.0.0
title: Service Desk (User Support & Tickets) — Public Summary
description: Placeholder module package intended for user support tickets. The plugin
  contains zero frontend files, zero controllers, zero routes, and only a single thin
  PHP wrapper (`S...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/public.en.md
managed_by: sync_private_docs
---
# Service Desk (User Support & Tickets)

- **Module ID:** `service-desk`
- **Status:** Stub (no UI, no routes)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 0 paths (0 operations)

## Summary

Placeholder module package intended for user support tickets. The plugin contains zero frontend files, zero controllers, zero routes, and only a single thin PHP wrapper (`Services/IncidentService.php`). Active Panel `/service-desk` routes are served by `panel-core`'s built-in Go **`ims`** domain.

## Capabilities

- **Stub module — no standalone ticketing UI or API routes exist in `0.12.1-dev`.**
- Use the built-in Panel **Overview -> IMS / Service Desk** (`/service-desk`, backed by Go `ims`) for incident tracking and ticket archival.

## Current Limitations & Caveats

- Stub module: 0 frontend files, 0 controllers, 0 declared routes, 0 dedicated OpenAPI paths (`paths: {}`).
- `registry/index.json` `slots.sidebar.order` is stale (`1` vs `17` on disk).

## Permissions

- `platform.tickets.read`
- `platform.tickets.manage`
