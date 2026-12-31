---
id: module-files-public
cluster: novus-os
category: modules-modules-files
order: 20
status: active
version: 1.1.0
title: Files & VFS File Manager — Public Summary
description: Browser-based Virtual File System (VFS) manager, Monaco code editor,
  resumable chunked uploads, optional direct HTTPS streaming uploads to `novus-agent`,
  archive compressio...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/public.en.md
managed_by: sync_private_docs
---
# Files & VFS File Manager

- **Module ID:** `files`
- **Status:** Active (Go control-plane)
- **Version:** `1.1.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 32 paths (32 operations)

## Summary

Browser-based Virtual File System (VFS) manager, Monaco code editor, resumable chunked uploads, optional direct HTTPS streaming uploads to `novus-agent`, archive compression/extraction with safety caps, ContainerFS access, file gateway permission repair, and remote cloud storage browsing.

## Capabilities

- Browse, stat, read, download, edit (Monaco Editor), write, mkdir, move, copy, delete, and chmod files inside scoped runtime volumes (`/api/vfs/*`).
- Compress and extract archives (`/api/vfs/compress`, `/api/vfs/extract`) with zip-bomb/size guardrails.
- Execute resumable chunked uploads (`upload/init`, `upload/chunk`, `upload/finalize`) and request direct agent upload tickets (`upload-ticket`).
- Browse and mutate container filesystems (`/api/container-fs/{list,read,write,mkdir,delete,rename}`).
- Browse, hash, stream, create directories, and delete objects in connected cloud storage mounts (`/api/vfs/cloud/*`).
- Manage file gateway options and run permission repairs (`/api/file-gateways/{list,options,save,fix-permissions}`).

## Current Limitations & Caveats

- Release archive `releases/files/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- `NovusFileSystem` gRPC service on `agent-core` only implements `ReadFileStream` (1/6 RPCs); active Go file operations use `NovusRuntimeSurface.Vfs*`.
- Some legacy PHP services are duplicated inside `modules/services/src/Backend/Services/Runtime/`.

## Permissions

- `platform.files.read`
- `platform.files.write`
