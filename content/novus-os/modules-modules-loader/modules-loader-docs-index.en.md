---
id: module-loader-index
cluster: novus-os
category: modules-modules-loader
order: 10
status: deferred-v1.1
version: 1.0.0
title: Loader Studio
description: Planned content delivery, FastDL game asset caching, transcoding, shortlink
  DNS provisioning, and temporary SFTP grant module. Legacy PHP and Vue assets remain
  in the modul...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/index.md
managed_by: sync_private_docs
---
# Loader Studio

> **Status:** Deferred v1.1 (fail-closed in Go) · **Module ID:** `loader` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Planned content delivery, FastDL game asset caching, transcoding, shortlink DNS provisioning, and temporary SFTP grant module. Legacy PHP and Vue assets remain in the modules tree, but `panel-core` explicitly omits all `/api/loader/*` endpoints in the Go release.

## Key Capabilities

- **Not active in current Go release (`0.12.1-dev`).**
- Planned surface (legacy reference only): project create/archive/activate, transcode triggering, shortlink management & DNS automation, and SFTP access grant/revoke/list.
- For current file distribution and SFTP access to instance volumes, use **Resources -> Files** (`files` module) and the agent SFTP listener (`:2022`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 0 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (0 paths, 0 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/user/resources-workflows.md`
