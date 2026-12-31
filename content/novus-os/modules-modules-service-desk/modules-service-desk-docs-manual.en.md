---
id: module-service-desk-manual
cluster: novus-os
category: modules-modules-service-desk
order: 40
status: stub
version: 1.0.0
title: Service Desk (User Support & Tickets) — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module service-desk.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/manual.md
managed_by: sync_private_docs
---
# Service Desk (User Support & Tickets) — User & Operator Manual

> **Status:** Stub (no UI, no routes) · **Module ID:** `service-desk` · **Version:** `1.0.0`

## 1. Overview

Placeholder module package intended for user support tickets. The plugin contains zero frontend files, zero controllers, zero routes, and only a single thin PHP wrapper (`Services/IncidentService.php`). Active Panel `/service-desk` routes are served by `panel-core`'s built-in Go **`ims`** domain.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- No active Go routes (`platform.tickets.*` in `module.json` are not seeded in `0014`; use `ims` / `platform.incident.manage`)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.tickets.read`
- `platform.tickets.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. Open `/service-desk` in `panel-core` to work with active **IMS** incidents (`ims` module).
2. To archive aged closed `sd_tickets` rows in `novus_sd`, rely on the `sd_archiver` worker or call `POST /api/ims/service-desk/archive`.

## 4. Environment & Runtime Controls

- `NOVUS_SD_ARCHIVE_MONTHS` *(on `novus-panel` `ims` domain)*

## 5. Active Control-Plane Endpoints (0 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

No active Go HTTP routes exist for this module in `panel-core` `0.12.1-dev` (`docs/openapi.yaml` has `paths: {}`).

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| Why is `/support` empty or missing? | `service-desk` plugin is a stub. `panel-core` maps `/service-desk` to its built-in Go `ims` domain instead. |
| Stale `slots.sidebar.order` in registry | `registry/index.json` lists `order: 1`, whereas `module.json` on disk is updated to `order: 17`. |

## 7. Known Caveats

- Stub module: 0 frontend files, 0 controllers, 0 declared routes, 0 dedicated OpenAPI paths (`paths: {}`).
- `registry/index.json` `slots.sidebar.order` is stale (`1` vs `17` on disk).

## 8. Related Guides

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/knowledge-base/known-limitations.md`
