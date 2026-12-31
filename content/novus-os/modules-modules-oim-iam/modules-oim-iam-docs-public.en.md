---
id: module-oim-iam-public
cluster: novus-os
category: modules-modules-oim-iam
order: 20
status: backend-only-in-modules
version: 1.0.0
title: OIM / IAM Access Governance — Public Summary
description: Provides role management, permission membership toggling, dynamic OIM
  policy groups (conditional IP allowlists and step-up MFA rules), and VFS path access
  rules (`vfs_acces...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/public.en.md
managed_by: sync_private_docs
---
# OIM / IAM Access Governance

- **Module ID:** `oim-iam`
- **Status:** Active Go backend (`iam`) · Backend-only in `modules` tree
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 16 paths (16 operations)

## Summary

Provides role management, permission membership toggling, dynamic OIM policy groups (conditional IP allowlists and step-up MFA rules), and VFS path access rules (`vfs_access_rules`). The Go backend is active in `panel-core`, while `modules/modules/oim-iam/src/Frontend/` contains only a 49-byte `style.css` stub (UI lives inside `panel-core`'s Users/Security views).

## Capabilities

- Retrieve IAM overview (`/api/iam/overview`) covering roles, permissions, and policy groups.
- Create, inspect, update, delete roles and toggle role-permission memberships (`/api/iam/role*`).
- Create, inspect, update, delete dynamic OIM policy groups and toggle mapped policies/roles (`/api/iam/policy-group*`).
- Manage VFS path access rules (`/api/iam/vfs-rules`, `/create`, `/delete`).

## Current Limitations & Caveats

- `src/Frontend/Oim/style.css` is a 49-byte comment stub (no Vue components/views/routes inside this module directory).
- Legacy `src/Backend/Modules/SecurityIAM/` duplicates 85+ non-IAM routes across `auth`, `sso`, `security`, `users`, and `profile`.

## Permissions

- `platform.iam.admin`
- `platform.access.manage`
