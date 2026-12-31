---
id: module-files-technical-spec
cluster: novus-os
category: modules-modules-files
order: 50
status: active
version: 1.1.0
title: Files & VFS File Manager — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module files.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/technical-spec.md
managed_by: sync_private_docs
---
# Files & VFS File Manager — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `files` |
| **Version (`module.json` on disk)** | `1.1.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `core` / `is_core=true` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Files\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /files`, `icon: folder-tree`, `order: 8`, `label: sidebar.files`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/files/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, NO-sig) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/runtime` + `internal/domains/transport` (32 OpenAPI paths; no dedicated `files` Go package)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **32 paths**, **32 operations**

## 3. Declared Permissions

- `platform.files.read`
- `platform.files.write`

## 4. Verified Source File Inventory

### `src/Backend/` (9 files)

- `Modules/FilesVFS/Http/controllers.php`
- `Modules/FilesVFS/Providers/files_vfs_http.php`
- `Modules/FilesVFS/Providers/files_vfs_runtime.php`
- `Modules/FilesVFS/Routes/api_file_gateways.php`
- `Modules/FilesVFS/Routes/api_vfs_container.php`
- `Modules/FilesVFS/Services/runtime_services.php`
- `Services/LocalVfsAdapter.php`
- `Services/VfsService.php`
- `Services/VfsUploadTicketService.php`

### `src/Frontend/` (16 files)

- `Files/routes.ts`
- `Files/style.css`
- `Files/components/CloudVfsExplorerSection.vue`
- `Files/components/CodeEditorModal.vue`
- `Files/components/FileBrowserWindow.vue`
- `Files/components/FileContextMenu.vue`
- `Files/components/MonacoEditor.vue`
- `Files/components/useFileAgent.js`
- `Files/components/useFileNavigation.js`
- `Files/components/useFileOperations.js`
- `Files/components/useFileUpload.js`
- `Files/components/useFilesContext.js`
- `Files/components/useVfsClient.js`
- `Files/services/vfsUploadService.ts`
- `Files/views/FileManagerFeatureModule.vue`
- `Files/views/FilesIndex.vue`

### `database/` (0 files)

*(none)*

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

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

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Release archive `releases/files/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- `NovusFileSystem` gRPC service on `agent-core` only implements `ReadFileStream` (1/6 RPCs); active Go file operations use `NovusRuntimeSurface.Vfs*`.
- Some legacy PHP services are duplicated inside `modules/services/src/Backend/Services/Runtime/`.
