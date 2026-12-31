---
id: module-backups-manual
cluster: novus-os
category: modules-modules-backups
order: 40
status: active
version: 1.1.0
title: Backups, Snapshots & Restore Drills — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module backups.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/manual.md
managed_by: sync_private_docs
---
# Backups, Snapshots & Restore Drills — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `backups` · **Version:** `1.1.0`

## 1. Overview

Orchestrates volume snapshots, website/database backups, scheduled backup plans, retention purging, encrypted remote cloud storage gateways (local vault and Zero-Knowledge vaults), signed download links, lock/unlock protection, and automated Restore Drills.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.backup.read`
- `platform.backup.create` (`admin`, `operator`)
- `platform.backup.restore` (`admin` direct; inherited by `global_admin`/`system_admin`)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.backups.read`
- `platform.backups.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Configure storage:** Open **Resources -> Backups -> Storages**. Verify the local vault is healthy or add a remote S3/SFTP/cloud destination and run **Probe** to confirm read/write access.
2. **Create a backup plan:** Open **Plans -> Create Plan**. Select target type (instance volume, website, or database), schedule, retention policy (within `BACKUPS_GLOBAL_RETENTION_DAYS`), and storage target.
3. **Protect a golden snapshot:** After a successful backup run, trigger **Lock** on baseline snapshots that must survive retention sweeps.
4. **Enable Restore Drills:** Turn on automated restore verification for production plans and inspect drill results under the Restore Drill view (`GoRestoreDrill.vue`).
5. **Download or restore:** Generate a time-limited download URL (`/api/backups/instance/download-url`) or trigger a restore directly against the target instance, website, or database.

## 4. Environment & Runtime Controls

- `BACKUPS_GLOBAL_RETENTION_DAYS`
- `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY`
- `NOVUS_BACKUP_STORAGE_PROVIDER`
- `NOVUS_BACKUP_STORAGE_BUCKET`

## 5. Active Control-Plane Endpoints (34 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/backup-plans` | GET /api/backup-plans |
| `POST` | `/api/backup-plans/create` | POST /api/backup-plans/create |
| `POST` | `/api/backup-plans/delete` | POST /api/backup-plans/delete |
| `GET` | `/api/backup-plans/get` | GET /api/backup-plans/get |
| `POST` | `/api/backup-plans/run` | POST /api/backup-plans/run |
| `POST` | `/api/backup-plans/run/queue` | POST /api/backup-plans/run/queue |
| `POST` | `/api/backup-plans/update` | POST /api/backup-plans/update |
| `GET` | `/api/backups` | GET /api/backups |
| `POST` | `/api/backups/artifacts/{artifact_id}/restore-drill` | Verify a catalogued ZK2 archive in an isolated workspace |
| `POST`, `GET` | `/api/backups/artifacts/{artifact_id}/webroot-copy` | Restore website files in a separate node-local directory |
| `POST` | `/api/backups/db` | POST /api/backups/db |
| `POST` | `/api/backups/db/queue` | POST /api/backups/db/queue |
| `POST` | `/api/backups/delete` | POST /api/backups/delete |
| `GET` | `/api/backups/delivery-runs` | List recent persistent backup runs |
| `POST` | `/api/backups/dispatch` | POST /api/backups/dispatch |
| `GET` | `/api/backups/download` | GET /api/backups/download |
| `GET`, `POST` | `/api/backups/instance` | GET /api/backups/instance |
| `GET` | `/api/backups/instance/download-url` | GET /api/backups/instance/download-url |
| `POST` | `/api/backups/instance/lock` | POST /api/backups/instance/lock |
| `POST` | `/api/backups/instance/restore` | POST /api/backups/instance/restore |
| `POST` | `/api/backups/instance/unlock` | POST /api/backups/instance/unlock |
| `GET` | `/api/backups/restore-drills/{operation_id}` | Read a ZK2 verification operation |
| `POST` | `/api/backups/restore/db` | POST /api/backups/restore/db |
| `POST` | `/api/backups/restore/site` | POST /api/backups/restore/site |
| `POST` | `/api/backups/site` | POST /api/backups/site |
| `POST` | `/api/backups/site/queue` | POST /api/backups/site/queue |
| `GET` | `/api/backups/storages` | GET /api/backups/storages |
| `POST` | `/api/backups/storages/clean` | POST /api/backups/storages/clean |
| `POST` | `/api/backups/storages/create` | POST /api/backups/storages/create |
| `POST` | `/api/backups/storages/delete` | POST /api/backups/storages/delete |
| `POST` | `/api/backups/storages/oauth-init` | POST /api/backups/storages/oauth-init |
| `POST` | `/api/backups/storages/probe` | POST /api/backups/storages/probe |
| `POST` | `/api/backups/storages/ssh-keygen` | POST /api/backups/storages/ssh-keygen |
| `POST` | `/api/backups/storages/update` | POST /api/backups/storages/update |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| Backup stays queued / never runs | Verify `novus-agent` is online and `NOVUS_AGENT_PANEL_URL` + shared secret/token are configured so `panel_command_worker` advertises `backup.dispatch.durable.v1`. |
| Download link rejected or expired | Check `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` consistency across restarts and request a fresh download URL. |
| Restore drill fails | Inspect `journalctl -u novus-panel | grep restore_drill_worker`, free disk space on the target node, and confirm the storage probe passes. |
| Retention did not delete a snapshot | Check whether the snapshot is locked (`instance/lock`); locked snapshots are intentionally exempt from `retention_purge`. |

## 7. Known Caveats

- Release archive `releases/backups/1.1.0/` is missing its `.sig.json` signature file; re-sign before enabling `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- `registry/index.json` still lists version `1.0.0` while `module.json` on disk is `1.1.0`.
- Legacy PHP files under `src/Backend/` are superseded by `panel-core/core-go/internal/domains/backups`.

## 8. Related Guides

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/operators/databases-and-dr.md`
- `panel-core/docs/reference/background-workers.md`
