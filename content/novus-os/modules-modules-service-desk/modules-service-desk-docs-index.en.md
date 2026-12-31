---
id: module-service-desk-index
cluster: novus-os
category: modules-modules-service-desk
order: 10
status: stub
version: 1.0.0
title: Service Desk (User Support & Tickets)
description: Placeholder module package intended for user support tickets. The plugin
  contains zero frontend files, zero controllers, zero routes, and only a single thin
  PHP wrapper (`S...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/index.md
managed_by: sync_private_docs
---
# Service Desk (User Support & Tickets)

> **Status:** Stub (no UI, no routes) · **Module ID:** `service-desk` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Placeholder module package intended for user support tickets. The plugin contains zero frontend files, zero controllers, zero routes, and only a single thin PHP wrapper (`Services/IncidentService.php`). Active Panel `/service-desk` routes are served by `panel-core`'s built-in Go **`ims`** domain.

## Key Capabilities

- **Stub module — no standalone ticketing UI or API routes exist in `0.12.1-dev`.**
- Use the built-in Panel **Overview -> IMS / Service Desk** (`/service-desk`, backed by Go `ims`) for incident tracking and ticket archival.

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 0 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (0 paths, 0 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/knowledge-base/known-limitations.md`
