---
id: module-users-manual
cluster: novus-os
category: modules-modules-users
order: 40
status: active
version: 1.0.0
title: User Directory & Account Lifecycle — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module users.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/manual.md
managed_by: sync_private_docs
---
# User Directory & Account Lifecycle — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `users` · **Version:** `1.0.0`

## 1. Overview

Administrative directory for creating/inviting operators, inspecting status/MFA readiness, assigning the 7 seeded system roles, toggling active/suspended status, resetting TOTP/MFA, revoking sessions, reviewing user audit logs, handling permission orders, and controlled impersonation.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `access.identity.read`
- `access.identity.manage`
- `access.user.manage` (`admin` direct; inherited upward)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.users.read`
- `platform.users.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Create or invite a user:** Open **System -> Users -> Invite/Create**, assign the lowest sufficient role (e.g., `viewer`, `operator`, `server_admin`, or `db_manager`), and note the assigned `NID-`.
2. **Audit MFA posture:** Filter users without TOTP/Passkey before elevating them to `admin`, `global_admin`, or `system_admin`.
3. **Respond to compromised account:** Toggle status to suspended, click **Revoke All Sessions**, reset MFA if needed, and review the **Audit** timeline.
4. **Handle permission requests:** Approve or deny pending permission orders from the queue with justification.

## 4. Environment & Runtime Controls

- No module-specific required environment variables.

## 5. Active Control-Plane Endpoints (20 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/users` | GET /api/users |
| `GET` | `/api/users/audit` | GET /api/users/audit |
| `GET` | `/api/users/authenticators` | GET /api/users/authenticators |
| `GET` | `/api/users/chronology` | GET /api/users/chronology |
| `POST` | `/api/users/create` | POST /api/users/create |
| `GET` | `/api/users/get` | GET /api/users/get |
| `GET` | `/api/users/identities` | GET /api/users/identities |
| `POST` | `/api/users/impersonate` | POST /api/users/impersonate |
| `POST` | `/api/users/impersonate/stop` | POST /api/users/impersonate/stop |
| `GET` | `/api/users/orders` | GET /api/users/orders |
| `POST` | `/api/users/orders/approve` | POST /api/users/orders/approve |
| `POST` | `/api/users/orders/create` | POST /api/users/orders/create |
| `POST` | `/api/users/orders/deny` | POST /api/users/orders/deny |
| `POST` | `/api/users/reset-mfa` | POST /api/users/reset-mfa |
| `POST` | `/api/users/reset-totp` | POST /api/users/reset-totp |
| `POST` | `/api/users/role` | POST /api/users/role |
| `POST` | `/api/users/session/revoke` | POST /api/users/session/revoke |
| `GET` | `/api/users/sessions` | GET /api/users/sessions |
| `POST` | `/api/users/sessions/revoke-all` | POST /api/users/sessions/revoke-all |
| `POST` | `/api/users/toggle` | POST /api/users/toggle |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `identity_mfa_unavailable` after promoting to `system_admin` | Enroll a WebAuthn Passkey first (`novus-panel bootstrap-passkey <NID>` or via Profile -> Security), or keep the account at `global_admin` during onboarding. |
| Action returns `forbidden` or `423` | Verify caller holds `platform.users.manage` and complete step-up TOTP verification if prompted. |

## 7. Known Caveats

- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/users`.

## 8. Related Guides

- `panel-core/docs/user/roles-and-access.md`
- `panel-core/docs/user/administration.md`
