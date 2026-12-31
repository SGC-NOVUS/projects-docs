---
id: module-overview-index
cluster: novus-os
category: modules-modules-overview
order: 10
status: active
version: 1.0.0
title: Overview & System Dashboard
description: Primary landing dashboard displaying selected node health, CPU/RAM/disk
  telemetry, running container/website counts, notifications, tasks feed, OS update
  checks, Docker ins...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/index.md
managed_by: sync_private_docs
---
# Overview & System Dashboard

> **Status:** Active (Go control-plane) · **Module ID:** `overview` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Primary landing dashboard displaying selected node health, CPU/RAM/disk telemetry, running container/website counts, notifications, tasks feed, OS update checks, Docker install helpers, and guarded host maintenance actions.

## Key Capabilities

- View summary KPIs, node list, snapshot telemetry, active tasks feed, notifications, and available system updates.
- Inspect node-scoped Docker status and host details for the currently selected node (`sgc.selected_node`).
- Execute guarded host operations (where authorized): clear cache, drop caches, kill process, reboot, repair agent, or install Docker.

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 22 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (22 paths, 22 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/overview-monitoring-ims.md`
