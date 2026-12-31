---
id: operator-runbook-databases-dr
cluster: novus-os
category: panel-core-panel-core-operators
order: 40
status: active
version: 0.12.1-dev
title: Runbook — Database Migrations & Disaster Recovery
description: Day-2 and DR runbook for PostgreSQL 18 migrations, backup verification
  via Restore Drills, off-host secret backups, and full control-plane recovery.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/databases-and-dr.md
managed_by: sync_private_docs
---
# Runbook: Database Migrations & Disaster Recovery

- **Prerequisites:** PostgreSQL 18 client tools (`psql`, `pg_dump`, `pg_restore`), encrypted off-host backup destination.
- **Risk:** High — schema migrations and restores affect control-plane state (`novus_os`, `novus_id`, `novus_sd`). Always take a backup first.

## 1. Pre-Upgrade PostgreSQL Backup

```bash
TS="$(date -u +%Y%m%dT%H%M%SZ)"
for db in novus_os novus_id novus_sd; do
  sudo -u postgres pg_dump -Fc "$db" > "/root/pg-backup-${db}-${TS}.dump"
done
```

Store dumps encrypted off-host alongside the secret bundle below.

## 2. Applying Migrations

```bash
export NOVUS_PG_MIGRATIONS_DIR="/opt/novus-deploy/database/migrations_pg"
# Local PostgreSQL
MIGRATE_AS_DATABASE_OWNER=1 GRANT_PANEL_RUNTIME=1 bash /opt/novus-deploy/deploy/migrate-postgres.sh
# External PostgreSQL (requires NOVUS_POSTGRES_DSN, NOVUS_ID_POSTGRES_DSN, NOVUS_SD_POSTGRES_DSN)
MIGRATE_AS_DATABASE_OWNER=0 GRANT_PANEL_RUNTIME=0 bash /opt/novus-deploy/deploy/migrate-postgres.sh
```

Note: both `0024_novus_os_vfs_upload_sessions_pg18.sql` and `0024_panel_backup_artifacts_pg18.sql` are idempotent and applied safely.

> **Role grant check:** After baseline migration, verify that `db_manager` (inherits `viewer` only in `0014`/`0042`) and `platform.registry.{read,admin}` (`0029`) have explicit `role_permissions` grants assigned if used in production. For `POST /api/databases/restore/copy` and `GET /api/databases/restore/copy/status`, confirm **mTLS** is active (`NOVUS_AGENT_GRPC_CLIENT_CA`) and Nginx sets `proxy_read_timeout 620s`.

## 3. Automated Restore Drills

Navigate to **Resources → Backups** and verify scheduled **Restore Drills** (`restore_drill_worker`) report green. A backup that has not passed a restore drill should not be relied upon for DR.

## 4. Full Control-Plane DR Restore

1. Prepare a fresh Linux host and install matching `novus-panel`, `novus-id`, and `novus-agent` versions.
2. Stop services: `systemctl stop novus-panel novus-id novus-agent`.
3. Restore the secret bundle:
   - `/etc/novus/secrets/master.sealed` (re-seal if `/etc/machine-id` or primary MAC changed — see `key-and-cert-rotation.md`)
   - `/etc/novus/secrets/novus-panel.env` and `novus-id.env`
   - `/etc/novus/panel-go/node.kek`
   - `/etc/novus/id-go/active.pem`
   - `/etc/novus/tls/`
   - `/etc/novus/agent.yaml` and `NOVUS_AGENT_STATE_ENCRYPTION_KEY`
4. Restore all three PostgreSQL databases:
   ```bash
   for db in novus_os novus_id novus_sd; do
     sudo -u postgres pg_restore --clean --if-exists -d "$db" "/root/pg-backup-${db}-${TS}.dump"
   done
   ```
5. Start services (`systemctl start novus-id novus-panel novus-agent`) and verify `/api/health`, login, and node telemetry.

## 5. Rollback

If an upgrade migration fails, stop `novus-panel` and `novus-id`, restore the pre-upgrade `.dump` files, restore previous binaries, and restart.
