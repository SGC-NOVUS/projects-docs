---
id: module-oim-iam-manual
cluster: novus-os
category: modules-modules-oim-iam
order: 40
status: backend-only-in-modules
version: 1.0.0
title: OIM / IAM Access Governance — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module oim-iam.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/manual.md
managed_by: sync_private_docs
---
# OIM / IAM Access Governance — User & Operator Manual

> **Status:** Active Go backend (`iam`) · Backend-only in `modules` tree · **Module ID:** `oim-iam` · **Version:** `1.0.0`

## 1. Overview

Provides role management, permission membership toggling, dynamic OIM policy groups (conditional IP allowlists and step-up MFA rules), and VFS path access rules (`vfs_access_rules`). The Go backend is active in `panel-core`, while `modules/modules/oim-iam/src/Frontend/` contains only a 49-byte `style.css` stub (UI lives inside `panel-core`'s Users/Security views).

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `iam.role.manage` (`admin`, `global_admin` direct; inherited by `system_admin`)
- `access.identity.manage`

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.iam.admin`
- `platform.access.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Audit current roles:** Open **System -> Users** (IAM section) or call `GET /api/iam/overview` to inspect the 7 seeded system roles and custom roles.
2. **Configure dynamic policy groups:** Create a policy group for privileged routes with conditional VPN/office IP allowlists and step-up MFA enforcement (`423 step_up_required`).
3. **Manage VFS rules:** Restrict non-admin access paths using `/api/iam/vfs-rules*` (never grant `platform.vfs.root` to untrusted roles).
4. **Verify readiness:** Run `novus-panel audit-oim-cutover` after bulk policy migrations.

## 4. Environment & Runtime Controls

- No module-specific required environment variables.

## 5. Active Control-Plane Endpoints (16 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/iam/overview` | GET /api/iam/overview |
| `GET` | `/api/iam/policy-group` | GET /api/iam/policy-group |
| `POST` | `/api/iam/policy-group/create` | POST /api/iam/policy-group/create |
| `POST` | `/api/iam/policy-group/delete` | POST /api/iam/policy-group/delete |
| `POST` | `/api/iam/policy-group/policy/toggle` | POST /api/iam/policy-group/policy/toggle |
| `POST` | `/api/iam/policy-group/role/toggle` | POST /api/iam/policy-group/role/toggle |
| `POST` | `/api/iam/policy-group/update` | POST /api/iam/policy-group/update |
| `GET` | `/api/iam/policy-groups` | GET /api/iam/policy-groups |
| `GET` | `/api/iam/role` | GET /api/iam/role |
| `POST` | `/api/iam/role/create` | POST /api/iam/role/create |
| `POST` | `/api/iam/role/delete` | POST /api/iam/role/delete |
| `POST` | `/api/iam/role/permission` | POST /api/iam/role/permission |
| `POST` | `/api/iam/role/update` | POST /api/iam/role/update |
| `GET` | `/api/iam/vfs-rules` | GET /api/iam/vfs-rules |
| `POST` | `/api/iam/vfs-rules/create` | POST /api/iam/vfs-rules/create |
| `POST` | `/api/iam/vfs-rules/delete` | POST /api/iam/vfs-rules/delete |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `novus-panel audit-oim-cutover` exits `3` | Inspect stdout for blocked legacy policies or unmapped role/permission records before switching enforcement. |
| No UI files inside `modules/oim-iam/src/Frontend/` | Expected — this plugin package is backend-only in `modules/`; live IAM screens are integrated into `panel-core`'s Users/Security UI. |
| Action returns `423 step_up_required` | Dynamic policy or route requires a fresh TOTP MFA verification before retrying. |

## 7. Known Caveats

- `src/Frontend/Oim/style.css` is a 49-byte comment stub (no Vue components/views/routes inside this module directory).
- Legacy `src/Backend/Modules/SecurityIAM/` duplicates 85+ non-IAM routes across `auth`, `sso`, `security`, `users`, and `profile`.

## 8. Related Guides

- `panel-core/docs/user/roles-and-access.md`
- `panel-core/docs/api-reference/authentication.md`
