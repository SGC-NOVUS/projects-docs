---
id: module-oim-iam-index
cluster: novus-os
category: modules-modules-oim-iam
order: 10
status: backend-only-in-modules
version: 1.0.0
title: OIM / IAM Access Governance
description: Provides role management, permission membership toggling, dynamic OIM
  policy groups (conditional IP allowlists and step-up MFA rules), and VFS path access
  rules (`vfs_acces...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/index.md
managed_by: sync_private_docs
---
# OIM / IAM Access Governance

> **Status:** Active Go backend (`iam`) · Backend-only in `modules` tree · **Module ID:** `oim-iam` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Provides role management, permission membership toggling, dynamic OIM policy groups (conditional IP allowlists and step-up MFA rules), and VFS path access rules (`vfs_access_rules`). The Go backend is active in `panel-core`, while `modules/modules/oim-iam/src/Frontend/` contains only a 49-byte `style.css` stub (UI lives inside `panel-core`'s Users/Security views).

## Key Capabilities

- Retrieve IAM overview (`/api/iam/overview`) covering roles, permissions, and policy groups.
- Create, inspect, update, delete roles and toggle role-permission memberships (`/api/iam/role*`).
- Create, inspect, update, delete dynamic OIM policy groups and toggle mapped policies/roles (`/api/iam/policy-group*`).
- Manage VFS path access rules (`/api/iam/vfs-rules`, `/create`, `/delete`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 16 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (16 paths, 16 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/roles-and-access.md`
- `panel-core/docs/api-reference/authentication.md`
