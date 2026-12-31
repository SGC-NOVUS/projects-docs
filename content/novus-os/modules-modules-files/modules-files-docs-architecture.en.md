---
id: module-files-architecture
cluster: novus-os
category: modules-modules-files
order: 30
status: active
version: 1.1.0
title: Files & VFS File Manager — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module files.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/architecture.md
managed_by: sync_private_docs
---
# Files & VFS File Manager — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/runtime` + `internal/domains/transport` (32 OpenAPI paths; no dedicated `files` Go package)
- **Legacy PHP plugin manifest (`modules/files/module.json`):** declares provider `Novus\Modules\Files\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /files`, `icon: folder-tree`, `order: 8`, `label: sidebar.files`)
- **Dependencies:** None

## Runtime Design Notes

- All filesystem operations run on `novus-agent` via `NovusRuntimeSurface.Vfs*` and `ContainerFs*` gRPC RPCs — note that `NovusFileSystem` only implements `ReadFileStream` (1/6 RPCs), so callers must not rely on its remaining 5 stub RPCs.
- Default containment mode on `novus-agent` is **`scoped_runtime`**, confining paths to `/var/lib/novus/volumes/{games,service,web}` with symlink-escape protection. Widening to `/` requires explicit `NOVUS_AGENT_VFS_POLICY_MODE=host_admin`.
- Standard Nginx reverse-proxy uploads allow `64 MiB` per request on `/api/vfs/upload/`; resumable chunked uploads default to `4 MiB` chunks up to `10 GiB` with a `2h` session TTL.
- Optional dedicated HTTPS streaming upload listener on `novus-agent` (`NOVUS_AGENT_UPLOAD_*`, HTTP/2) accepts single-use panel-signed upload tickets (`/api/vfs/upload-ticket`) bypassing the panel proxy.
- Archive operations enforce safety limits (`512 MiB` archive, `10,000` entries, `1 GiB` single extracted file, `4 GiB` total extracted size).

## Environment Variables Affecting This Module

- `NOVUS_AGENT_VFS_POLICY_MODE` (`scoped_runtime` default)
- `NOVUS_AGENT_UPLOAD_HTTPS_URL`
- `NOVUS_PANEL_UPLOAD_AGENT_ID`
- `NOVUS_AGENT_UPLOAD_*` (4 vars on agent)

## Source Tree Footprint (`modules/files/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 9 | Legacy PHP reference implementation |
| `src/Frontend/` | 16 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Release archive `releases/files/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- `NovusFileSystem` gRPC service on `agent-core` only implements `ReadFileStream` (1/6 RPCs); active Go file operations use `NovusRuntimeSurface.Vfs*`.
- Some legacy PHP services are duplicated inside `modules/services/src/Backend/Services/Runtime/`.
