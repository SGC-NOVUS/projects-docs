---
id: module-backups-public
cluster: novus-os
category: modules-modules-backups
order: 20
status: active
version: 1.1.0
title: Backups, Snapshots & Restore Drills — Public Summary
description: Orchestrates volume snapshots, website/database backups, scheduled backup
  plans, retention purging, encrypted remote cloud storage gateways (local vault and
  Zero-Knowledge...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/public.en.md
managed_by: sync_private_docs
---
# Backups, Snapshots & Restore Drills

- **Module ID:** `backups`
- **Status:** Active (Go control-plane)
- **Version:** `1.1.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 34 paths (36 operations)

## Summary

Orchestrates volume snapshots, website/database backups, scheduled backup plans, retention purging, encrypted remote cloud storage gateways (local vault and Zero-Knowledge vaults), signed download links, lock/unlock protection, and automated Restore Drills.

## Capabilities

- Create on-demand backups for sites (`/api/backups/site`, `/site/queue`), databases (`/api/backups/db`, `/db/queue`), and container instances (`/api/backups/instance`).
- Define reusable backup plans (`/api/backup-plans*`) with cron/interval schedules, storage target selection, retention limits, and manual run triggers.
- Restore site, database, and instance snapshots (`restore/site`, `restore/db`, `instance/restore`) plus webroot copy (`artifacts/{id}/webroot-copy`).
- Lock and unlock critical baseline snapshots (`instance/lock`, `instance/unlock`) so `retention_purge` cannot delete them.
- Manage backup storage backends (`/api/backups/storages*`): create, update, probe connectivity, initialize OAuth, generate SSH keys, clean stale artifacts, and inspect delivery runs.
- Run automated Restore Drills (`restore-drills/`) verifying backup integrity into an isolated scratch target before cleaning up.

## Current Limitations & Caveats

- Release archive `releases/backups/1.1.0/` is missing its `.sig.json` signature file; re-sign before enabling `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- `registry/index.json` still lists version `1.0.0` while `module.json` on disk is `1.1.0`.
- Legacy PHP files under `src/Backend/` are superseded by `panel-core/core-go/internal/domains/backups`.

## Permissions

- `platform.backups.read`
- `platform.backups.manage`
