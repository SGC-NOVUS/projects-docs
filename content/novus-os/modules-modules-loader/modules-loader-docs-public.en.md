---
id: module-loader-public
cluster: novus-os
category: modules-modules-loader
order: 20
status: deferred-v1.1
version: 1.0.0
title: Loader Studio — Public Summary
description: Planned content delivery, FastDL game asset caching, transcoding, shortlink
  DNS provisioning, and temporary SFTP grant module. Legacy PHP and Vue assets remain
  in the modul...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/public.en.md
managed_by: sync_private_docs
---
# Loader Studio

- **Module ID:** `loader`
- **Status:** Deferred v1.1 (fail-closed in Go)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 0 paths (0 operations)

## Summary

Planned content delivery, FastDL game asset caching, transcoding, shortlink DNS provisioning, and temporary SFTP grant module. Legacy PHP and Vue assets remain in the modules tree, but `panel-core` explicitly omits all `/api/loader/*` endpoints in the Go release.

## Capabilities

- **Not active in current Go release (`0.12.1-dev`).**
- Planned surface (legacy reference only): project create/archive/activate, transcode triggering, shortlink management & DNS automation, and SFTP access grant/revoke/list.
- For current file distribution and SFTP access to instance volumes, use **Resources -> Files** (`files` module) and the agent SFTP listener (`:2022`).

## Current Limitations & Caveats

- Deferred v1.1 — zero active Go routes and zero OpenAPI 3.1 paths (`paths: {}`).
- Legacy PHP files in `src/Backend/` are non-executable reference artifacts.

## Permissions

- `platform.loader.read`
- `platform.loader.manage`
