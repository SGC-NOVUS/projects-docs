---
id: module-files-manual
cluster: novus-os
category: modules-modules-files
order: 40
status: active
version: 1.1.0
title: Files & VFS File Manager — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module files.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/manual.md
managed_by: sync_private_docs
---
# Files & VFS File Manager — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `files` · **Version:** `1.1.0`

## 1. Overview

Browser-based Virtual File System (VFS) manager, Monaco code editor, resumable chunked uploads, optional direct HTTPS streaming uploads to `novus-agent`, archive compression/extraction with safety caps, ContainerFS access, file gateway permission repair, and remote cloud storage browsing.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.vfs.read`
- `platform.vfs.write`
- `platform.vfs.root` (`admin`, `global_admin`, `system_admin`; critical)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.files.read`
- `platform.files.write`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Pick node & scope:** Open **Resources -> Files**, select the target node in the top bar, and open the target instance/site volume (or a mounted cloud storage root).
2. **Edit configuration files:** Click any text/config file to open it in the Monaco editor (`CodeEditorModal.vue`), edit, and save atomically.
3. **Upload large files:** For multi-gigabyte archives, use the chunked uploader (or enable `NOVUS_AGENT_UPLOAD_*` for direct browser-to-agent HTTP/2 streaming).
4. **Fix ownership/permissions:** If a container or PHP-FPM site reports permission errors after upload, run **Fix Permissions** (`/api/file-gateways/fix-permissions`).
5. **Alternative SFTP access:** Connect to port `2022` on the node with authorized instance credentials (note: `:2022` is **SFTP-only** — SSH shell and `exec` are disabled).

## 4. Environment & Runtime Controls

- `NOVUS_AGENT_VFS_POLICY_MODE` (`scoped_runtime` default)
- `NOVUS_AGENT_UPLOAD_HTTPS_URL`
- `NOVUS_PANEL_UPLOAD_AGENT_ID`
- `NOVUS_AGENT_UPLOAD_*` (4 vars on agent)

## 5. Active Control-Plane Endpoints (32 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/container-fs/delete` | POST /api/container-fs/delete |
| `GET` | `/api/container-fs/list` | GET /api/container-fs/list |
| `POST` | `/api/container-fs/mkdir` | POST /api/container-fs/mkdir |
| `GET` | `/api/container-fs/read` | GET /api/container-fs/read |
| `POST` | `/api/container-fs/rename` | POST /api/container-fs/rename |
| `POST` | `/api/container-fs/write` | POST /api/container-fs/write |
| `POST` | `/api/file-gateways/fix-permissions` | POST /api/file-gateways/fix-permissions |
| `GET` | `/api/file-gateways/list` | GET /api/file-gateways/list |
| `GET` | `/api/file-gateways/options` | GET /api/file-gateways/options |
| `POST` | `/api/file-gateways/save` | POST /api/file-gateways/save |
| `POST` | `/api/vfs/chmod` | POST /api/vfs/chmod |
| `POST` | `/api/vfs/cloud/delete` | POST /api/vfs/cloud/delete |
| `GET` | `/api/vfs/cloud/list` | GET /api/vfs/cloud/list |
| `POST` | `/api/vfs/cloud/mkdir` | POST /api/vfs/cloud/mkdir |
| `POST` | `/api/vfs/cloud/sha256` | POST /api/vfs/cloud/sha256 |
| `GET` | `/api/vfs/cloud/storages` | GET /api/vfs/cloud/storages |
| `GET` | `/api/vfs/cloud/stream` | GET /api/vfs/cloud/stream |
| `POST` | `/api/vfs/compress` | POST /api/vfs/compress |
| `POST` | `/api/vfs/copy` | POST /api/vfs/copy |
| `POST` | `/api/vfs/delete` | POST /api/vfs/delete |
| `GET` | `/api/vfs/download` | GET /api/vfs/download |
| `POST` | `/api/vfs/extract` | POST /api/vfs/extract |
| `GET` | `/api/vfs/list` | GET /api/vfs/list |
| `POST` | `/api/vfs/mkdir` | POST /api/vfs/mkdir |
| `POST` | `/api/vfs/move` | POST /api/vfs/move |
| `GET` | `/api/vfs/read` | GET /api/vfs/read |
| `GET` | `/api/vfs/stat` | GET /api/vfs/stat |
| `POST` | `/api/vfs/upload-ticket` | POST /api/vfs/upload-ticket |
| `POST` | `/api/vfs/upload/chunk` | POST /api/vfs/upload/chunk |
| `POST` | `/api/vfs/upload/finalize` | POST /api/vfs/upload/finalize |
| `POST` | `/api/vfs/upload/init` | POST /api/vfs/upload/init |
| `POST` | `/api/vfs/write` | POST /api/vfs/write |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `upload_https_listener_config_incomplete` | Set all four `NOVUS_AGENT_UPLOAD_*` variables on `novus-agent`, or unset all four to disable direct uploads. |
| `upload_tls_key_permissions_insecure` | Run `chmod 0600 <NOVUS_AGENT_UPLOAD_TLS_KEY>` on the agent host and restart `novus-agent`. |
| Path denied / symlink escape error | Expected under `scoped_runtime` mode when targeting paths outside `/var/lib/novus/volumes/{games,service,web}` or crossing symlinks. |
| Archive extract rejected | Archive exceeded safety caps (`512 MiB` archive, `10,000` entries, `1 GiB` single file, or `4 GiB` total extracted bytes). |

## 7. Known Caveats

- Release archive `releases/files/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- `NovusFileSystem` gRPC service on `agent-core` only implements `ReadFileStream` (1/6 RPCs); active Go file operations use `NovusRuntimeSurface.Vfs*`.
- Some legacy PHP services are duplicated inside `modules/services/src/Backend/Services/Runtime/`.

## 8. Related Guides

- `panel-core/docs/user/resources-workflows.md`
- `agent-core/docs/VFS.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
