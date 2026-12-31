---
id: module-services-public
cluster: novus-os
category: modules-modules-services
order: 20
status: active
version: 1.2.0
title: Services, Docker Game Servers, Nodes & Network Channels — Public Summary
description: Core workload orchestration module managing Docker game servers and service
  apps, paired `novus-agent` nodes (registration, health, OS lifecycle, GitHub release
  check & `Up...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/public.en.md
managed_by: sync_private_docs
---
# Services, Docker Game Servers, Nodes & Network Channels

- **Module ID:** `services`
- **Status:** Active (Go control-plane · `matrices` API deferred v1.1)
- **Version:** `1.2.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 101 paths (104 operations)

## Summary

Core workload orchestration module managing Docker game servers and service apps, paired `novus-agent` nodes (registration, health, OS lifecycle, GitHub release check & `UpdateAgent`), network channel pools/aliases, Steam GSLT/Workshop integrations, signed module registry, preserving reinstalls, cross-node transfers (disabled by default), and storage mounts. Note: the **Matrices Editor** (`/matrices`, `/api/matrices*`) is deferred v1.1.

## Capabilities

- Node lifecycle (`/api/nodes/{node_id}/*`, 20 paths): health, telemetry, OS updates/snapshots, Ubuntu Pro, network quotas, GitHub release check, and `UpdateAgent`.
- Instance lifecycle (`/api/instances/*`, 46 paths): discovery, create/provision, power controls, power schedules, adopt, rebuild-image, stats, live event stream, preserving reinstall, cross-node transfer, and client views (`/api/client/servers*`, 9 paths).
- Network channel pool (`/api/network-channels/*`, 11 paths): list, node-summary, create, batch create, assign, unbind, swap primary/reserve, bulk-release, preview-allocation.
- Steam game server tooling (`/api/steam/*`, 6 paths), storage mounts (`/api/mounts*`, 4 paths), and signed module registry (`/api/registry/*`, 5 paths).

## Current Limitations & Caveats

- Four-way version drift: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (signed `.sig.json` present).
- Matrices Editor (`src/Frontend/Matrices/`) is deferred v1.1 and excluded from `AppShell.vue` and OpenAPI 3.1.
- Duplicate nested wizard components exist under `src/Frontend/Services/components/components/`, and legacy PHP `src/Backend/Services/Runtime/` duplicates VFS/Scheduler files.

## Permissions

- `platform.instances.read`
- `platform.instances.manage`
- `platform.nodes.read`
- `platform.nodes.manage`
