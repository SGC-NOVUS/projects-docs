---
id: module-users-public
cluster: novus-os
category: modules-modules-users
order: 20
status: active
version: 1.0.0
title: User Directory & Account Lifecycle — Public Summary
description: Administrative directory for creating/inviting operators, inspecting
  status/MFA readiness, assigning the 7 seeded system roles, toggling active/suspended
  status, resetting...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/public.en.md
managed_by: sync_private_docs
---
# User Directory & Account Lifecycle

- **Module ID:** `users`
- **Status:** Active (Go control-plane)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 20 paths (20 operations)

## Summary

Administrative directory for creating/inviting operators, inspecting status/MFA readiness, assigning the 7 seeded system roles, toggling active/suspended status, resetting TOTP/MFA, revoking sessions, reviewing user audit logs, handling permission orders, and controlled impersonation.

## Capabilities

- List, fetch, create, update, and delete user accounts (`/api/users`, `/get`, `/create`, `/update`, `/delete`).
- Assign roles (`/role`), toggle active/suspended state (`/toggle`), reset TOTP (`/reset-totp`) or all MFA (`/reset-mfa`).
- Inspect authenticators, linked social identities, active sessions, and audit logs (`/authenticators`, `/identities`, `/sessions`, `/audit`).
- Revoke a single session (`/session/revoke`) or all sessions (`/sessions/revoke-all`).
- Review and approve/deny permission orders (`/orders`, `/orders/{create,approve,deny}`) and run audited impersonation (`/impersonate`).

## Current Limitations & Caveats

- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/users`.

## Permissions

- `platform.users.read`
- `platform.users.manage`
