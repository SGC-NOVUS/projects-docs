---
id: module-databases-index
cluster: novus-os
category: modules-modules-databases
order: 10
status: active
version: 1.0.0
title: Databases (PostgreSQL & MariaDB Management)
description: 'Manages customer and workload databases (MariaDB 11.4+ and PostgreSQL
  18) across registered agent nodes: database/user CRUD, grants, table inspection,
  privilege flushes, SQ...'
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/index.md
managed_by: sync_private_docs
---
# Databases (PostgreSQL & MariaDB Management)

> **Status:** Active (Go control-plane) · **Module ID:** `databases` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Manages customer and workload databases (MariaDB 11.4+ and PostgreSQL 18) across registered agent nodes: database/user CRUD, grants, table inspection, privilege flushes, SQL exports, migration preview/run, and mTLS-protected `restore/copy` artifact transfers.

## Key Capabilities

- Discover database-capable nodes (`/api/databases/nodes`), list databases (`/api/databases/list`), inspect mappings (`/mapping`), tables (`/tables`), users (`/users`), and grants (`/grants`).
- Create and drop databases (`/create`, `/drop`), manage users (`/users/create`, `/users/password`, `/users/drop`), grant/revoke privileges (`/grant`, `/revoke`), and flush privileges (`/flush-privileges`).
- Export SQL dumps (`/api/databases/export`), preview/execute schema migrations (`/migration/preview`, `/migration/run`), and run cross-node `restore/copy` with status polling (`/restore/copy`, `/restore/copy/status`).
- Manage instance-scoped databases (`/api/instances/databases*`: list, create, delete, reset-password).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 23 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (23 paths, 23 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/manual/resources/databases.md`
- `panel-core/docs/reference/database-migrations.md`
