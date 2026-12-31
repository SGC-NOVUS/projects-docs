---
id: module-backups-index
cluster: novus-os
category: modules-modules-backups
order: 10
status: active
version: 1.1.0
title: Backups, Snapshots & Restore Drills
description: Orchestrates volume snapshots, website/database backups, scheduled backup
  plans, retention purging, encrypted remote cloud storage gateways (local vault and
  Zero-Knowledge...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/index.md
managed_by: sync_private_docs
---
# Backups, Snapshots & Restore Drills

> **Status:** Active (Go control-plane) · **Module ID:** `backups` · **Disk Version:** `1.1.0` · **Registry Version:** `1.0.0`

Orchestrates volume snapshots, website/database backups, scheduled backup plans, retention purging, encrypted remote cloud storage gateways (local vault and Zero-Knowledge vaults), signed download links, lock/unlock protection, and automated Restore Drills.

## Key Capabilities

- Create on-demand backups for sites (`/api/backups/site`, `/site/queue`), databases (`/api/backups/db`, `/db/queue`), and container instances (`/api/backups/instance`).
- Define reusable backup plans (`/api/backup-plans*`) with cron/interval schedules, storage target selection, retention limits, and manual run triggers.
- Restore site, database, and instance snapshots (`restore/site`, `restore/db`, `instance/restore`) plus webroot copy (`artifacts/{id}/webroot-copy`).
- Lock and unlock critical baseline snapshots (`instance/lock`, `instance/unlock`) so `retention_purge` cannot delete them.
- Manage backup storage backends (`/api/backups/storages*`): create, update, probe connectivity, initialize OAuth, generate SSH keys, clean stale artifacts, and inspect delivery runs.
- Run automated Restore Drills (`restore-drills/`) verifying backup integrity into an isolated scratch target before cleaning up.

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 34 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (34 paths, 36 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/operators/databases-and-dr.md`
- `panel-core/docs/reference/background-workers.md`
