---
id: module-users-index
cluster: novus-os
category: modules-modules-users
order: 10
status: active
version: 1.0.0
title: User Directory & Account Lifecycle
description: Administrative directory for creating/inviting operators, inspecting
  status/MFA readiness, assigning the 7 seeded system roles, toggling active/suspended
  status, resetting...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/index.md
managed_by: sync_private_docs
---
# User Directory & Account Lifecycle

> **Status:** Active (Go control-plane) · **Module ID:** `users` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Administrative directory for creating/inviting operators, inspecting status/MFA readiness, assigning the 7 seeded system roles, toggling active/suspended status, resetting TOTP/MFA, revoking sessions, reviewing user audit logs, handling permission orders, and controlled impersonation.

## Key Capabilities

- List, fetch, create, update, and delete user accounts (`/api/users`, `/get`, `/create`, `/update`, `/delete`).
- Assign roles (`/role`), toggle active/suspended state (`/toggle`), reset TOTP (`/reset-totp`) or all MFA (`/reset-mfa`).
- Inspect authenticators, linked social identities, active sessions, and audit logs (`/authenticators`, `/identities`, `/sessions`, `/audit`).
- Revoke a single session (`/session/revoke`) or all sessions (`/sessions/revoke-all`).
- Review and approve/deny permission orders (`/orders`, `/orders/{create,approve,deny}`) and run audited impersonation (`/impersonate`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 20 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (20 paths, 20 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/roles-and-access.md`
- `panel-core/docs/user/administration.md`
