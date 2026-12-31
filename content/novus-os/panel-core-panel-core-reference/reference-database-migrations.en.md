---
id: panel-core-database-migrations
cluster: novus-os
category: panel-core-panel-core-reference
order: 40
status: active
version: 0.12.1-dev
title: PostgreSQL 18 Schema & Migrations
description: Architecture of the three control-plane PostgreSQL 18 databases (novus_os,
  novus_id, novus_sd), 83 active migrations (0001-0082), SECURITY DEFINER functions,
  and optional data-plane MariaDB.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/database-migrations.md
managed_by: sync_private_docs
---
# PostgreSQL 18 Schema & Migrations

NOVUS-OS uses **PostgreSQL 18** exclusively for control-plane persistence across **three isolated databases**. SQLite is not used.

## Control-Plane Databases

| Database | Primary Owner / Role | Contents |
| --- | --- | --- |
| `novus_os` | `novus_panel` | Nodes, instances, backups, websites metadata, scheduler, monitoring, settings, branding, OIM/IAM policy state, transfer state |
| `novus_id` | `novus_panel` (migrations) / `novus_id` (runtime) | Users (`NID-*`), roles (`0014`), sessions, Passkeys, TOTP, OAuth2 clients, tokens, `nomenclature_counters` |
| `novus_sd` | `novus_panel` | IMS / Service Desk incidents and archive records |

An optional customer **MariaDB 11.4+** instance (port `3306`, configured via `PAYLOAD_DB_*`) hosts user-created databases for hosted websites and game servers. Clean PostgreSQL-only installs do not require `PAYLOAD_DB_*`.

## Migration Inventory (`database/migrations_pg/`)

- **Active PostgreSQL 18 SQL files:** **83** files spanning prefixes **`0001`–`0082`**.
  - Breakdown by prefix: `47` `novus_os`, `23` `novus_id`, `1` `novus_sd` (`0013`), `12` unprefixed (`0001`, `0015–0020`, `0024_panel_backup_artifacts`, `0026–0028`, `0051`).
- **Known numbering anomaly:** prefix `0024_` appears on **two** files:
  - `0024_novus_os_vfs_upload_sessions_pg18.sql`
  - `0024_panel_backup_artifacts_pg18.sql`
  Both are idempotent and applied safely by `deploy/migrate-postgres.sh`.
- **Legacy directory:** `database/migrations/` contains 46 historical non-PG18 files retained for reference only.

## Running Migrations

`deploy/migrate-postgres.sh` requires **all three** DSNs (`novus_os`, `novus_id`, `novus_sd`) and `NOVUS_PG_MIGRATIONS_DIR`:

```bash
export NOVUS_PG_MIGRATIONS_DIR="/opt/novus-deploy/database/migrations_pg"
# Local PostgreSQL (peer auth as database owner + runtime grants)
MIGRATE_AS_DATABASE_OWNER=1 GRANT_PANEL_RUNTIME=1 bash /opt/novus-deploy/deploy/migrate-postgres.sh
# External PostgreSQL (DSN auth)
MIGRATE_AS_DATABASE_OWNER=0 GRANT_PANEL_RUNTIME=0 bash /opt/novus-deploy/deploy/migrate-postgres.sh
```

After migrating `novus_id` locally, `deploy/templates/novus-id-postgres-grants.sql` applies least-privilege runtime grants to the `novus_id` role.

> **Seeded permission grant notes (`0014`, `0029`, `0042`):** Total seeded permissions = **53** (`50` in `0014` + `2` in `0029` + `1` in `0042`). Role **`db_manager`** inherits `viewer` and starts with **zero direct `role_permissions` grants**; **`platform.registry.{read,admin}`** (`0029`) also seed with zero direct role grants. Assign them explicitly if used.

## `SECURITY DEFINER` PostgreSQL Functions

To preserve least-privilege database roles without granting direct `INSERT`/`UPDATE`/`DELETE` on sensitive tables, three migrations define narrow `SECURITY DEFINER` functions (with locked `search_path`):

| Migration | Database | Functions | Purpose |
| --- | --- | --- | --- |
| `0062_novus_os_transfer_assignment_guard_pg18.sql` | `novus_os` | 2 guard functions | Enforces safe instance transfer assignment invariants |
| `0069_novus_os_transfer_port_reservation_pg18.sql` | `novus_os` | 2 reservation functions | Atomic transfer port reservation checks |
| `0082_novus_id_oauth_clients_owner_pg18.sql` | `novus_id` | `novus_id_create_owned_oauth_client`, `novus_id_update_owned_oauth_client`, `novus_id_rotate_owned_oauth_client_secret`, `novus_id_delete_owned_oauth_client` | Keeps `novus_id` DB role **SELECT-only** on `oauth_clients` while enabling self-service OAuth2 apps (enforces `owner_user_id`, `is_trusted = false`, max **10** apps per user) |
