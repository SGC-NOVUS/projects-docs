---
id: module-databases-manual
cluster: novus-os
category: modules-modules-databases
order: 40
status: active
version: 1.0.0
title: Databases (PostgreSQL & MariaDB Management) — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module databases.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/manual.md
managed_by: sync_private_docs
---
# Databases (PostgreSQL & MariaDB Management) — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `databases` · **Version:** `1.0.0`

## 1. Overview

Manages customer and workload databases (MariaDB 11.4+ and PostgreSQL 18) across registered agent nodes: database/user CRUD, grants, table inspection, privilege flushes, SQL exports, migration preview/run, and mTLS-protected `restore/copy` artifact transfers.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.database.manage` (`admin`, `global_admin`, `operator`)
- `platform.database.backup.export` (`admin`, `global_admin`)
- `platform.database.backup.restore` (`0042`, `admin`, `global_admin`; critical)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.databases.read`
- `platform.databases.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Select target node:** Open **Resources -> Databases** and confirm the target node is `online` and reports database runtime availability.
2. **Create database & user:** Create the database first, then create a dedicated least-privilege user with a strong random password and narrow host constraint (avoid wildcard `%` unless strictly required).
3. **Assign grants:** Grant only the privileges required by the application and confirm via the **Grants** view.
4. **Take a pre-change export:** Run **Export** or create a backup plan in **Backups** before schema changes or destructive drops.
5. **Restore or copy across nodes:** Use **Restore / Copy** only when mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`) is enabled on both panel and agent; monitor progress via `/api/databases/restore/copy/status`.

## 4. Environment & Runtime Controls

- `PAYLOAD_DB_HOST` *(optional)*
- `PAYLOAD_DB_PORT` *(optional)*
- `PAYLOAD_DB_DATABASE` *(optional)*
- `PAYLOAD_DB_USERNAME` *(optional)*
- `PAYLOAD_DB_PASS_FILE` *(optional)*

## 5. Active Control-Plane Endpoints (23 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/databases/create` | POST /api/databases/create |
| `POST` | `/api/databases/drop` | POST /api/databases/drop |
| `POST` | `/api/databases/export` | Export a client MariaDB schema to a node-local artifact |
| `POST` | `/api/databases/flush-privileges` | POST /api/databases/flush-privileges |
| `POST` | `/api/databases/grant` | POST /api/databases/grant |
| `GET` | `/api/databases/grants` | GET /api/databases/grants |
| `GET` | `/api/databases/list` | List client databases on a managed MariaDB node |
| `GET` | `/api/databases/mapping` | GET /api/databases/mapping |
| `POST` | `/api/databases/migration/preview` | POST /api/databases/migration/preview |
| `POST` | `/api/databases/migration/run` | POST /api/databases/migration/run |
| `GET` | `/api/databases/nodes` | List registered nodes for MariaDB inventory |
| `POST` | `/api/databases/restore/copy` | Restore a MariaDB export into a new schema on the selected node |
| `GET` | `/api/databases/restore/copy/status` | Read the caller's MariaDB restore operation |
| `POST` | `/api/databases/revoke` | POST /api/databases/revoke |
| `GET` | `/api/databases/tables` | GET /api/databases/tables |
| `GET` | `/api/databases/users` | GET /api/databases/users |
| `POST` | `/api/databases/users/create` | POST /api/databases/users/create |
| `POST` | `/api/databases/users/drop` | POST /api/databases/users/drop |
| `POST` | `/api/databases/users/password` | POST /api/databases/users/password |
| `GET` | `/api/instances/databases` | GET /api/instances/databases |
| `POST` | `/api/instances/databases/create` | POST /api/instances/databases/create |
| `POST` | `/api/instances/databases/delete` | POST /api/instances/databases/delete |
| `POST` | `/api/instances/databases/reset-password` | POST /api/instances/databases/reset-password |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `database_restore_transfer_failed` | Confirm mTLS is enabled on the target agent (`NOVUS_AGENT_GRPC_CLIENT_CA`), verify sufficient free disk space, and confirm the source artifact exists. |
| 504 Gateway Timeout on large restore/copy | Verify Nginx applies `proxy_read_timeout 620s` on `/api/databases/restore/copy` and monitor `/api/databases/restore/copy/status`. |
| MariaDB unavailable on fresh install | Expected in clean PostgreSQL-only installs where `PAYLOAD_DB_*` is intentionally unset. |
| Permission denied for user | Verify the operator holds `db_manager` or `platform.databases.manage` (and complete MFA step-up if `423 step_up_required` is returned). |

## 7. Known Caveats

- Control-plane databases (`novus_os`, `novus_id`, `novus_sd`) are intentionally blocked from tenant database management UI/API.
- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/databases`.

## 8. Related Guides

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/manual/resources/databases.md`
- `panel-core/docs/reference/database-migrations.md`
