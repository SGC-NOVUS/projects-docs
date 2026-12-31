---
id: module-ims-index
cluster: novus-os
category: modules-modules-ims
order: 10
status: active
version: 1.0.0
title: IMS (Incident Management System)
description: Tracks infrastructure incidents, outages, maintenance windows, severity/SLA
  previews, incident lifecycle transitions, Telegram alert tests, and archival of
  closed `sd_ticke...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/index.md
managed_by: sync_private_docs
---
# IMS (Incident Management System)

> **Status:** Active (Go control-plane) · **Module ID:** `ims` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Tracks infrastructure incidents, outages, maintenance windows, severity/SLA previews, incident lifecycle transitions, Telegram alert tests, and archival of closed `sd_tickets` records in the isolated `novus_sd` PostgreSQL 18 database.

## Key Capabilities

- List, fetch, validate, create, update, close, and delete infrastructure incidents (`/api/ims/incidents*`).
- View aggregate incident statistics (`/api/ims/stats`) and SLA target previews (`/api/ims/sla/preview`).
- Test Telegram incident notifications (`/api/ims/telegram/test`).
- Archive aged closed Service Desk tickets (`/api/ims/service-desk/archive`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 11 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (11 paths, 11 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `panel-core/docs/reference/database-migrations.md`
