---
id: module-loader-manual
cluster: novus-os
category: modules-modules-loader
order: 40
status: deferred-v1.1
version: 1.0.0
title: Loader Studio — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module loader.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/manual.md
managed_by: sync_private_docs
---
# Loader Studio — User & Operator Manual

> **Status:** Deferred v1.1 (fail-closed in Go) · **Module ID:** `loader` · **Version:** `1.0.0`

## 1. Overview

Planned content delivery, FastDL game asset caching, transcoding, shortlink DNS provisioning, and temporary SFTP grant module. Legacy PHP and Vue assets remain in the modules tree, but `panel-core` explicitly omits all `/api/loader/*` endpoints in the Go release.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.loader.manage` (seeded in `0014`, runtime deferred v1.1)
- `platform.loader.publish` (seeded in `0014`, runtime deferred v1.1)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.loader.read`
- `platform.loader.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. Use **Resources -> Files** (VFS) or SFTP (`:2022`) for asset uploads and **Infrastructure -> Websites** (Nginx static preset) for HTTP FastDL hosting today.
2. Track v1.1 status in `panel-core/docs/knowledge-base/known-limitations.md`.

## 4. Environment & Runtime Controls

- No module-specific required environment variables.

## 5. Active Control-Plane Endpoints (0 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

No active Go HTTP routes exist for this module in `panel-core` `0.12.1-dev` (`docs/openapi.yaml` has `paths: {}`).

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| 404 on `/api/loader/*` or missing sidebar item | Expected in `0.12.1-dev`; Loader Studio is deferred v1.1. |

## 7. Known Caveats

- Deferred v1.1 — zero active Go routes and zero OpenAPI 3.1 paths (`paths: {}`).
- Legacy PHP files in `src/Backend/` are non-executable reference artifacts.

## 8. Related Guides

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/user/resources-workflows.md`
