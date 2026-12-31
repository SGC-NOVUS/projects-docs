---
id: module-monitoring-index
cluster: novus-os
category: modules-modules-monitoring
order: 10
status: active
version: 1.0.0
title: Monitoring, Probes & Public Status Pages
description: Schedules multi-protocol health probes (`http`, `tcp`, `ping`, `dns`,
  `a2s`) executed by paired `novus-agent` nodes, tracks probe history and telemetry
  series, serves publi...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/index.md
managed_by: sync_private_docs
---
# Monitoring, Probes & Public Status Pages

> **Status:** Active (Go control-plane) · **Module ID:** `monitoring` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Schedules multi-protocol health probes (`http`, `tcp`, `ping`, `dns`, `a2s`) executed by paired `novus-agent` nodes, tracks probe history and telemetry series, serves public status pages and embeddable SVG/JS/iframe widgets, and coordinates optional WAN traffic billing cycles.

## Key Capabilities

- CRUD monitoring targets (`/api/monitoring/targets*`), run ad-hoc probes (`/probe`), force scheduler ticks (`/tick`), and inspect history/telemetry series (`/history`, `/telemetry/series`).
- Manage public status pages (`/public-page/default`, `/status-pages`, `/status-pages/save`), publish status incidents (`/status-pages/incidents/publish`), and trigger AI incident summaries (`/status-pages/incidents/ai-report`).
- Serve public widgets (`/api/v1/public/monitoring/{page_uuid}`: summary, `badge.svg`, `frame`, `widget.js`).
- Serve cached game map thumbnails (`/api/maps/thumb/{map}`, `/cache/map_thumbs/{map}`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 21 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (21 paths, 21 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
