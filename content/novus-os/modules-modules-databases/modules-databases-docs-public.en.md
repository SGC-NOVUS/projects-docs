---
id: module-databases-public
cluster: novus-os
category: modules-modules-databases
order: 20
status: active
version: 1.0.0
title: Databases (PostgreSQL & MariaDB Management) — Public Summary
description: 'Manages customer and workload databases (MariaDB 11.4+ and PostgreSQL
  18) across registered agent nodes: database/user CRUD, grants, table inspection,
  privilege flushes, SQ...'
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/public.en.md
managed_by: sync_private_docs
---
# Databases (PostgreSQL & MariaDB Management)

- **Module ID:** `databases`
- **Status:** Active (Go control-plane)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 23 paths (23 operations)

## Summary

Manages customer and workload databases (MariaDB 11.4+ and PostgreSQL 18) across registered agent nodes: database/user CRUD, grants, table inspection, privilege flushes, SQL exports, migration preview/run, and mTLS-protected `restore/copy` artifact transfers.

## Capabilities

- Discover database-capable nodes (`/api/databases/nodes`), list databases (`/api/databases/list`), inspect mappings (`/mapping`), tables (`/tables`), users (`/users`), and grants (`/grants`).
- Create and drop databases (`/create`, `/drop`), manage users (`/users/create`, `/users/password`, `/users/drop`), grant/revoke privileges (`/grant`, `/revoke`), and flush privileges (`/flush-privileges`).
- Export SQL dumps (`/api/databases/export`), preview/execute schema migrations (`/migration/preview`, `/migration/run`), and run cross-node `restore/copy` with status polling (`/restore/copy`, `/restore/copy/status`).
- Manage instance-scoped databases (`/api/instances/databases*`: list, create, delete, reset-password).

## Current Limitations & Caveats

- Control-plane databases (`novus_os`, `novus_id`, `novus_sd`) are intentionally blocked from tenant database management UI/API.
- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/databases`.

## Permissions

- `platform.databases.read`
- `platform.databases.manage`
