---
id: module-files-index
cluster: novus-os
category: modules-modules-files
order: 10
status: active
version: 1.1.0
title: Files & VFS File Manager
description: Browser-based Virtual File System (VFS) manager, Monaco code editor,
  resumable chunked uploads, optional direct HTTPS streaming uploads to `novus-agent`,
  archive compressio...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/index.md
managed_by: sync_private_docs
---
# Files & VFS File Manager

> **Status:** Active (Go control-plane) · **Module ID:** `files` · **Disk Version:** `1.1.0` · **Registry Version:** `1.0.0`

Browser-based Virtual File System (VFS) manager, Monaco code editor, resumable chunked uploads, optional direct HTTPS streaming uploads to `novus-agent`, archive compression/extraction with safety caps, ContainerFS access, file gateway permission repair, and remote cloud storage browsing.

## Key Capabilities

- Browse, stat, read, download, edit (Monaco Editor), write, mkdir, move, copy, delete, and chmod files inside scoped runtime volumes (`/api/vfs/*`).
- Compress and extract archives (`/api/vfs/compress`, `/api/vfs/extract`) with zip-bomb/size guardrails.
- Execute resumable chunked uploads (`upload/init`, `upload/chunk`, `upload/finalize`) and request direct agent upload tickets (`upload-ticket`).
- Browse and mutate container filesystems (`/api/container-fs/{list,read,write,mkdir,delete,rename}`).
- Browse, hash, stream, create directories, and delete objects in connected cloud storage mounts (`/api/vfs/cloud/*`).
- Manage file gateway options and run permission repairs (`/api/file-gateways/{list,options,save,fix-permissions}`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 32 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (32 paths, 32 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/resources-workflows.md`
- `agent-core/docs/VFS.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
