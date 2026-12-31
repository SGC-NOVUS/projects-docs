---
id: module-services-index
cluster: novus-os
category: modules-modules-services
order: 10
status: active
version: 1.2.0
title: Services, Docker Game Servers, Nodes & Network Channels
description: Core workload orchestration module managing Docker game servers and service
  apps, paired `novus-agent` nodes (registration, health, OS lifecycle, GitHub release
  check & `Up...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/index.md
managed_by: sync_private_docs
---
# Services, Docker Game Servers, Nodes & Network Channels

> **Status:** Active (Go control-plane · `matrices` API deferred v1.1) · **Module ID:** `services` · **Disk Version:** `1.2.0` · **Registry Version:** `1.0.0`

Core workload orchestration module managing Docker game servers and service apps, paired `novus-agent` nodes (registration, health, OS lifecycle, GitHub release check & `UpdateAgent`), network channel pools/aliases, Steam GSLT/Workshop integrations, signed module registry, preserving reinstalls, cross-node transfers (disabled by default), and storage mounts. Note: the **Matrices Editor** (`/matrices`, `/api/matrices*`) is deferred v1.1.

## Key Capabilities

- Node lifecycle (`/api/nodes/{node_id}/*`, 20 paths): health, telemetry, OS updates/snapshots, Ubuntu Pro, network quotas, GitHub release check, and `UpdateAgent`.
- Instance lifecycle (`/api/instances/*`, 46 paths): discovery, create/provision, power controls, power schedules, adopt, rebuild-image, stats, live event stream, preserving reinstall, cross-node transfer, and client views (`/api/client/servers*`, 9 paths).
- Network channel pool (`/api/network-channels/*`, 11 paths): list, node-summary, create, batch create, assign, unbind, swap primary/reserve, bulk-release, preview-allocation.
- Steam game server tooling (`/api/steam/*`, 6 paths), storage mounts (`/api/mounts*`, 4 paths), and signed module registry (`/api/registry/*`, 5 paths).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 101 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (101 paths, 104 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/infrastructure-workflows.md`
- `panel-core/docs/operators/nodes-and-agent-updates.md`
- `agent-core/docs/PAIRING.md`
- `agent-core/docs/REFERENCE_RPC_AND_INTENTS.md`
