---
id: user-resources-workflows
cluster: novus-os
category: panel-core-panel-core-manual
order: 60
status: active
version: 0.12.1-dev
title: 'Resources: Databases, Files & Backups'
description: Exhaustive guide to Databases (/databases + GoDatabases.vue), Files VFS
  & Cloud Explorer (/files), SFTP (:2022), and Backups (/backups + 10 modals + Rclone
  Crypt Zero-Knowledge + GoRestoreDrill.vue).
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/resources-workflows.md
managed_by: sync_private_docs
---
# Resources: Databases, Files & Backups

Covers the **Resources** sidebar group: **Databases (`/databases`)**, **Files (`/files`)**, and **Backups (`/backups`)**.

---

## 1. Databases (`/databases`, `DatabasesIndex.vue` + `GoDatabases.vue`)

Control-plane PostgreSQL 18 stores (`novus_os`, `novus_id`, `novus_sd`) are **strictly isolated** and never exposed as tenant targets. Customer databases run on optional MariaDB 11.4+ (`PAYLOAD_DB_*`) or node-local engines managed through signed `novus-agent` intents (`database.*`).

### Primary Tabs & Modals (`DatabasesIndex.vue`)
- **Tabs:** `databases` · `users`.
- **Modals:**
  - `databases-create-db` — **`name`** (required), `charset`, `collation` (`POST /api/databases/create`)
  - `databases-user-modal` — **`user`** (required), `host`, `password` (`/users/create`, `/users/password`, `/users/drop`)
  - `databases-grants-modal` — assign/revoke per-database privileges & flush privileges (`/flush-privileges`)
  - `databases-tables-drawer` — read-only table inspection
- **Node precondition:** A non-empty `nodeAgentId` must be selected (`GET /api/databases/nodes`).

### Go Runtime Operations Panel (`GoDatabases.vue`, `<details data-panel-operations>`)
Mounted inside the Go embedded build for **mTLS-verified artifact restore/copy and export** (`POST /api/databases/restore/copy`, `GET /api/databases/restore/copy/status`, `POST /api/databases/export`):

| Field | Exact Client Validation Rule |
| --- | --- |
| **`restore_node_agent_id`** | `required` (target node UUIDv7) |
| **`artifact_id`** | UUID regex `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}` |
| **`operation_id`** | UUID regex `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}` |
| **`target_name`** | **`[A-Za-z0-9_\-]{1,64}`** (new schema/DB target) |
| **`totp`** *(export & restore)* | **`[0-9]{6}`** (`inputmode="numeric"`, 6-digit MFA step-up code) |

> **mTLS & timeout requirements:** `database.artifact.read` and `database.artifact.restore_copy` require verified **mTLS** (`NOVUS_AGENT_GRPC_CLIENT_CA`). Default Nginx config sets `proxy_read_timeout 620s` on `/api/databases/restore/copy`.

> **Role seeding reminder:** The `db_manager` role inherits `viewer` and starts with **zero direct `role_permissions` grants** in `0014`/`0042`. An administrator must grant `platform.database.manage`, `platform.database.backup.export`, and/or `platform.database.backup.restore` before delegating DBA duties to a `db_manager` account.

---

## 2. Files, VFS & Cloud Storage (`/files`, `FileManagerFeatureModule.vue`)

### Containment & Security Boundary
- Default `novus-agent` mode is **`scoped_runtime`**, restricting all paths to **`/var/lib/novus/volumes/{games,service,web}`** with symlink-escape prevention.
- Control-plane secrets (`/etc/novus/`, TLS keys, `master.sealed`, `node.kek`, `active.pem`) are never browsable.
- Widening roots to `/` requires explicit `NOVUS_AGENT_VFS_POLICY_MODE=host_admin` (emits startup warning).
- Additional per-user/per-role path limits (`ro`/`rw`) can be enforced via `vfs_access_rules` (`/api/iam/vfs-rules*`).

### Workspace Features & Components
- **Multi-window browser** (`FileBrowserWindow.vue`, context menu `FileContextMenu.vue`): open multiple folders side-by-side, filter via `searchQuery` and `treeFilter`, bulk actions via multi-select checkboxes.
- **Code editor** (`CodeEditorModal.vue` / `MonacoEditor.vue`, `@guolao/vue-monaco-editor`): edit config and source files with syntax highlighting and atomic save (`POST /api/vfs/write`).
- **Image preview modal:** `vfs-image-preview`.
- **Operations:** `list`, `mkdir`, `move`, `copy`, `delete`, `chmod`, `compress`, `extract` (`/api/vfs/*`).
- **Cloud VFS Explorer** (`CloudVfsExplorerSection.vue`): browse connected cloud storages (`/api/vfs/cloud/{storages,list,stream,sha256,mkdir,delete}`).

### Upload Modes & Hard Safety Limits

| Mode / Action | Default Limit / Behavior |
| --- | --- |
| **Standard proxied upload** | **`64 MiB`** max per request in default Nginx config (`/api/vfs/upload/`) |
| **Resumable chunked upload** (`upload/init`, `upload/chunk`, `upload/finalize`) | **`4 MiB`** chunks, up to **`10 GiB`** total, **`2-hour`** session TTL |
| **Direct HTTPS VFS streaming upload** (`upload-ticket`) | Bypasses Nginx via `novus-agent` dedicated HTTP/2 listener (requires all 4 `NOVUS_AGENT_UPLOAD_*` vars on agent; `0600` key) |
| **Archive compress / extract** | **`512 MiB`** max archive · **`10,000`** max entries · **`1 GiB`** max single extracted file · **`4 GiB`** max total extracted output |
| **SFTP listener (`:2022`)** | **SFTP-only** — SSH shell and `exec` handlers are intentionally disabled |

---

## 3. Backups & Restore Drills (`/backups`, `BackupsIndex.vue` + `GoRestoreDrill.vue`)

Executed asynchronously by `backup_tick`, `retention_purge`, and `restore_drill_worker` on `novus-panel`, paired with `novus-agent`'s outbound `panel_command_worker` (`backup.dispatch.durable.v1`).

### 4 Primary Tabs
`sites` · `dbs` · `plans` · `storages`.

### All 10 Backup Modals & Exact Validation Bounds

| Modal ID | Purpose | Key Fields & Validation |
| --- | --- | --- |
| **`backups-storage-wizard`** | Smart Connect / **Rclone Crypt Zero-Knowledge AES-256-GCM** storage setup | `name`, `title`, `storage_class`, `chunk_size`, `path_layout.{base_folder,template}`, `rclone_params.{access_key_id,secret_access_key,bucket,endpoint,client_id,client_secret,host,port,user,pass,url}`, `encryption.{enabled,filename_encryption,password,salt}`, **`retention.max_days`** (`1..3650`), **`retention.max_copies`** (`1..500`) |
| **`backups-retention-modal`** | Storage retention & quota auto-cleanup | **`max_days`** (`1..3650`), **`max_copies`** (`1..500`), **`quota_high_threshold`** (`50..99` %), **`quota_free_target`** (`5..50` %) |
| **`backups-plan-modal`** | Automated backup plan CRUD | `name`, `source_type`, `source_target`, `cloud_target`, `schedule_cron`, **`retention_days`** (`1..3650`), `active` |
| **`backups-dispatch-modal`** | On-demand multi-storage backup dispatch | `domain`, `db_name`, `selectedStorages`, `components.{database,nginx_vhost,ssl_certs,webroot}` |
| **`backups-recovery-key-modal`** | Export/display Zero-Knowledge storage recovery material | Store offline immediately — lost encryption keys make cloud archives unrecoverable |
| **`backups-create-site`** / **`backups-create-db`** | Manual immediate site or database backup | `/api/backups/site`, `/api/backups/db` |
| **`backups-restore-site`** / **`backups-restore-db`** | Restore selected archive onto target | `/api/backups/restore/site`, `/api/backups/restore/db` |
| **`backups-confirm-modal`** | Destructive action confirmation | Deletes selected artifact/storage/plan |

### Automated Restore Drills Panel (`GoRestoreDrill.vue`, `<details data-panel-operations>`)
Verifies recoverability by restoring an artifact into an isolated scratch target, validating integrity, and cleaning up:
- **`artifact_id`** — `required`, UUID regex (`maxlength=36`)
- **`operation_id`** — `required`, UUID regex (`maxlength=36`)
- **`delivery_run_id`** — optional UUID (`GET /api/backups/delivery-runs`)
- **`backup_copy_totp`** — `^\d{6}$` (6-digit TOTP step-up verification)

### Snapshot Locking & Signed Downloads
- **Lock / Unlock:** Critical baseline backups can be locked so `retention_purge` skips them.
- **Global retention cap:** Governed by `BACKUPS_GLOBAL_RETENTION_DAYS`.
- **Download links:** Signed with `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` and expire automatically.
- **Local vault path:** `/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS`.
