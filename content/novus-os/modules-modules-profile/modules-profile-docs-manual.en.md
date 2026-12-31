---
id: module-profile-manual
cluster: novus-os
category: modules-modules-profile
order: 40
status: active
version: 1.0.0
title: Operator Profile, Passkeys, API Keys & SSH Keys — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module profile.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/manual.md
managed_by: sync_private_docs
---
# Operator Profile, Passkeys, API Keys & SSH Keys — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `profile` · **Version:** `1.0.0`

## 1. Overview

Personal account workspace inside the panel (`/profile`) for updating display metadata, avatar, username, password, active sessions, linked social identities, connected SSO services, Steam API key, client SSH keys, API keys (`GoAPIKeys.vue`), and WebAuthn Passkeys (`GoPasskeys.vue`).

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- Authenticated session (`panelRegistry.profile.module: null`, always accessible)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.profile.read`
- `platform.profile.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Enroll MFA immediately after first login:** Open **Profile -> Security**, enable TOTP + save recovery codes, then register at least two Passkeys.
2. **Generate or add SSH keys:** Open **SSH Keys** to upload your public key or generate a keypair (save private keys offline).
3. **Create automation API keys:** Open **API Keys**, grant minimal scopes, copy the token immediately, and pass it as `Authorization: Bearer <KEY>`.
4. **Audit sessions periodically:** Revoke unrecognized sessions and unused connected SSO services.

## 4. Environment & Runtime Controls

- No module-specific required environment variables.

## 5. Active Control-Plane Endpoints (17 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET`, `POST` | `/api/client/account/ssh-keys` | GET /api/client/account/ssh-keys |
| `POST` | `/api/client/account/ssh-keys/delete` | POST /api/client/account/ssh-keys/delete |
| `POST` | `/api/client/account/ssh-keys/generate` | POST /api/client/account/ssh-keys/generate |
| `GET` | `/api/profile` | GET /api/profile |
| `POST` | `/api/profile/avatar` | POST /api/profile/avatar |
| `POST` | `/api/profile/avatar/clear` | POST /api/profile/avatar/clear |
| `GET` | `/api/profile/birthday-protocol` | GET /api/profile/birthday-protocol |
| `POST` | `/api/profile/password` | POST /api/profile/password |
| `POST` | `/api/profile/sessions/revoke` | POST /api/profile/sessions/revoke |
| `POST` | `/api/profile/sessions/revoke-others` | POST /api/profile/sessions/revoke-others |
| `POST` | `/api/profile/social/unlink` | POST /api/profile/social/unlink |
| `GET` | `/api/profile/sso/services` | GET /api/profile/sso/services |
| `POST` | `/api/profile/sso/services/revoke` | POST /api/profile/sso/services/revoke |
| `POST` | `/api/profile/steam/api-key` | POST /api/profile/steam/api-key |
| `POST` | `/api/profile/steam/api-key/clear` | POST /api/profile/steam/api-key/clear |
| `POST` | `/api/profile/update` | POST /api/profile/update |
| `POST` | `/api/profile/username` | POST /api/profile/username |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| Cannot unlink a social login provider | At least one active authentication method (password, Passkey, or another linked provider) must remain on the account. |
| Avatar upload rejected | Verify file format and size limits enforced by Nginx/handler. |

## 7. Known Caveats

- `/api/client/account` is mapped to the `security` module OpenAPI slice (owned by `security/delivery/http/api_keys.go`), while SSH key paths under `/api/client/account/ssh-keys*` belong to `profile`.

## 8. Related Guides

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
