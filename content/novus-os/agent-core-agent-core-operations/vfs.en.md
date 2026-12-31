---
id: agent-core-vfs
cluster: novus-os
category: agent-core-agent-core-operations
order: 80
status: active
version: 0.8.1-dev
title: VFS & Container Filesystem
description: Filesystem isolation modes (scoped_runtime vs host_admin), symlink protection,
  upload sessions, archive extraction limits, and dedicated HTTPS upload streaming.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/VFS.md
managed_by: sync_private_docs
---
# VFS & Container Filesystem

`pkg/vfs` enforces strict filesystem containment for all file-management RPCs (`NovusRuntimeSurface.Vfs*`, `ContainerFs*`, and `vfs.*` signed intents).

## Policy Modes

| Mode | Allowed Roots | Startup Behavior |
| --- | --- | --- |
| **`scoped_runtime`** *(default)* | `NOVUS_AGENT_VFS_SCOPED_ROOTS` (default: `/var/lib/novus/volumes/games`, `/var/lib/novus/volumes/service`, `/var/lib/novus/volumes/web`) | Standard production isolation |
| **`host_admin`** | `/` | Explicit opt-in only via `NOVUS_AGENT_VFS_POLICY_MODE=host_admin`; logs a warning at startup |

Legacy alias compatibility: if only `NOVUS_AGENT_VFS_ALLOWED_ROOTS` is set (without `NOVUS_AGENT_VFS_POLICY_MODE`), the loader emits a deprecation warning and stays in `scoped_runtime` mode.

## Path & Symlink Hardening

- `resolvePath()` rejects traversal escapes (`..`) and verifies symlink targets stay inside the active root allowlist so tenant containers cannot escape into `/etc/novus/`, `/var/lib/novus-panel/`, or host binaries.
- Classic host-level websites under `/www/sites/` are isolated separately through dedicated `vhost.*` intents.

## Upload Sessions & Archive Limits

Resumable upload sessions live in memory with a **2-hour TTL**. Defaults enforced by `internal/config/config.go`:

| Limit | Environment Variable | Default |
| --- | --- | --- |
| Max upload session bytes | `NOVUS_AGENT_VFS_UPLOAD_MAX_BYTES` | `10 GiB` |
| Max upload chunk bytes | `NOVUS_AGENT_VFS_UPLOAD_MAX_CHUNK_BYTES` | `4 MiB` |
| Max compressed archive bytes | `NOVUS_AGENT_VFS_EXTRACT_MAX_ARCHIVE_BYTES` | `512 MiB` |
| Max archive entries | `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRIES` | `10000` |
| Max single extracted file | `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRY_BYTES` | `1 GiB` |
| Max total extracted output | `NOVUS_AGENT_VFS_EXTRACT_MAX_OUTPUT_BYTES` | `4 GiB` |

## Dedicated HTTPS Stream Upload

For large browser uploads directly to the node, enable the optional TLS-only listener using all four `NOVUS_AGENT_UPLOAD_*` variables (see [Configuration](CONFIGURATION.md)). Every `POST /api/v1/vfs/stream-upload` requires a single-use signed ticket and an allowlisted `Origin`. Serve HTTP/2 at the TLS termination point so browsers can stream Fetch request bodies without buffering.

## `NovusFileSystem` Service Note

Although `proto/novus_fs.proto` (`NovusFileSystem`) is registered on the gRPC server, only `ReadFileStream` is implemented today. Use `NovusRuntimeSurface.Vfs*` and `ContainerFs*` for directory listing, stat, write, delete, permissions, compress/extract, and chunked uploads.
