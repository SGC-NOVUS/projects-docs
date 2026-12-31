---
id: module-novus-id-manual
cluster: novus-os
category: modules-modules-novus-id
order: 40
status: active-standalone
version: 1.1.0
title: NOVUS•ID SSO & OIDC Provider — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module novus-id.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/manual.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO & OIDC Provider — User & Operator Manual

> **Status:** Active (standalone Go binary `novus-id` + `novusidadmin`) · **Module ID:** `novus-id` · **Version:** `1.1.0`

## 1. Overview

Standalone OpenID Connect / OAuth 2.0 Identity Provider (`https://id.domain.com`, loopback `127.0.0.1:18086`) signing RS256 JWTs with PKCE S256, WebAuthn Passkeys, TOTP 2FA, social account linking, self-service Account Portal, and user-owned OAuth2 apps (`0082`, max 10 apps, `is_trusted=false`).

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.settings.manage` (for `/api/novusid/admin/*` and `/api/sso/*`)
- Scope `account.manage` (for `/api/v1/account/*` Bearer tokens)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `auth:login`
- `auth:users:read`
- `auth:sessions:write`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **End users — secure account:** Sign in at `https://id.domain.com/account`, enroll TOTP + save recovery codes offline, and register at least two WebAuthn Passkeys.
2. **Developers — create an owned OAuth2 app (`0082`):** Open **Account Portal -> OAuth Apps**, enter app name and HTTPS Redirect URI(s), optionally upload a logo, copy Client ID & Secret (shown once), and configure Authorization Code + PKCE `S256` against `/.well-known/openid-configuration`.
3. **Admins — manage trusted clients:** Use Panel **Administration -> Settings -> Authentication** or CLI `novus-id client-register <id> <redirect-uri>` / `client-rotate <id> <redirect-uri>`.
4. **Admins — rotate RSA signing keys:** Publish the retiring public key in `NOVUS_ID_RETIRED_JWKS_FILE`, replace `active.pem`, restart `novus-id`, verify both keys in `/.well-known/jwks.json`, then remove the retired key after max token TTL.

## 4. Environment & Runtime Controls

- `NOVUS_ID_HTTP_ADDR` (`127.0.0.1:18086` loopback mandatory)
- `NOVUS_ID_POSTGRES_DSN` (`novus_id`)
- `NOVUS_ID_ISSUER`
- `NOVUS_ID_SIGNER_FILE`
- `NOVUS_ID_PASSKEY_ORIGIN`
- `NOVUS_ID_REGISTRATION_ENABLED`
- `NOVUS_ID_RETIRED_JWKS_FILE`
- `NOVUS_ID_RETIRED_PUBLIC_KEYS`

## 5. Active Control-Plane Endpoints (71 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/.well-known/jwks.json` | GET /.well-known/jwks.json |
| `GET` | `/.well-known/openid-configuration` | GET /.well-known/openid-configuration |
| `GET` | `/api/novusid/admin/audit` | GET /api/novusid/admin/audit |
| `POST` | `/api/novusid/admin/audit/revoke-session` | POST /api/novusid/admin/audit/revoke-session |
| `GET` | `/api/novusid/admin/clients` | GET /api/novusid/admin/clients |
| `POST` | `/api/novusid/admin/clients/create` | POST /api/novusid/admin/clients/create |
| `POST` | `/api/novusid/admin/clients/delete` | POST /api/novusid/admin/clients/delete |
| `DELETE` | `/api/novusid/admin/clients/logo` | DELETE /api/novusid/admin/clients/logo |
| `POST` | `/api/novusid/admin/clients/logo/fetch` | POST /api/novusid/admin/clients/logo/fetch |
| `POST` | `/api/novusid/admin/clients/logo/upload` | POST /api/novusid/admin/clients/logo/upload |
| `POST` | `/api/novusid/admin/clients/rotate-secret` | POST /api/novusid/admin/clients/rotate-secret |
| `POST` | `/api/novusid/admin/clients/update` | POST /api/novusid/admin/clients/update |
| `GET`, `POST` | `/api/novusid/admin/external` | Read dynamic external OIDC SSO configuration from panel_settings |
| `POST` | `/api/novusid/admin/external/probe` | Probe an external OIDC issuer discovery endpoint |
| `GET` | `/api/novusid/admin/mail-gateways` | GET /api/novusid/admin/mail-gateways |
| `POST` | `/api/novusid/admin/mail-gateways/save` | POST /api/novusid/admin/mail-gateways/save |
| `POST` | `/api/novusid/admin/mail-gateways/test` | POST /api/novusid/admin/mail-gateways/test |
| `GET` | `/api/novusid/admin/overview` | GET /api/novusid/admin/overview |
| `GET` | `/api/novusid/admin/providers` | GET /api/novusid/admin/providers |
| `POST` | `/api/novusid/admin/providers/save` | POST /api/novusid/admin/providers/save |
| `POST` | `/api/novusid/admin/settings` | POST /api/novusid/admin/settings |
| `GET`, `POST` | `/api/sso/clients` | GET /api/sso/clients |
| `POST` | `/api/sso/clients/delete` | POST /api/sso/clients/delete |
| `POST` | `/api/sso/clients/secret` | POST /api/sso/clients/secret |
| `POST` | `/api/sso/clients/update` | POST /api/sso/clients/update |
| `GET` | `/api/sso/overview` | GET /api/sso/overview |
| `POST` | `/api/sso/settings` | POST /api/sso/settings |
| `GET` | `/api/v1/account/applications` | List connected OAuth applications |
| `POST` | `/api/v1/account/applications/revoke` | Revoke an OAuth application grant and its tokens |
| `GET` | `/api/v1/account/audit` | List recent account security audit events with IP and device summary |
| `GET` | `/api/v1/account/identities` | List linked social identities and available providers |
| `POST` | `/api/v1/account/identities/link/{provider}` | Start linking a social identity provider to the authenticated account |
| `POST` | `/api/v1/account/identities/unlink` | Unlink a social identity provider (blocks removing last login method) |
| `DELETE` | `/api/v1/account/identities/{provider}` | Unlink a social identity provider (blocks removing last login method) |
| `GET`, `POST` | `/api/v1/account/oauth-apps` | List self-service owned OAuth2 applications for the current user |
| `POST` | `/api/v1/account/oauth-apps/delete` | Delete an owned OAuth2 application |
| `POST` | `/api/v1/account/oauth-apps/rotate-secret` | Rotate client secret for an owned OAuth2 application |
| `POST` | `/api/v1/account/oauth-apps/update` | Update redirect URIs or metadata for an owned OAuth2 application |
| `GET` | `/api/v1/account/overview` | Full NOVUS-ID account overview (profile, linked identities, passkeys, sessions, apps, audit) |
| `GET` | `/api/v1/account/passkeys` | List active WebAuthn passkeys for the account |
| `POST` | `/api/v1/account/passkeys/delete` | Revoke a passkey (blocks removing last login method) |
| `POST` | `/api/v1/account/passkeys/register/finish` | Complete WebAuthn passkey registration |
| `POST` | `/api/v1/account/passkeys/register/options` | Begin WebAuthn passkey registration |
| `DELETE` | `/api/v1/account/passkeys/{credential_id}` | Revoke a passkey (blocks removing last login method) |
| `POST` | `/api/v1/account/password` | Change account password with step-up MFA verification |
| `GET`, `PATCH`, `POST` | `/api/v1/account/profile` | Read NOVUS-ID account profile |
| `GET` | `/api/v1/account/sessions` | List active account sessions with real IP and parsed device metadata |
| `POST` | `/api/v1/account/sessions/revoke` | Revoke a specific session |
| `POST` | `/api/v1/account/sessions/revoke-others` | Revoke all sessions other than the current session |
| `POST` | `/api/v1/account/totp/confirm` | Confirm TOTP enrollment and issue 10 one-time recovery codes |
| `POST` | `/api/v1/account/totp/disable` | Disable TOTP and clear recovery codes with step-up verification |
| `POST` | `/api/v1/account/totp/recovery-codes/regenerate` | Regenerate 10 one-time recovery codes with step-up verification |
| `POST` | `/api/v1/account/totp/reset` | Atomically reset TOTP secret and regenerate recovery codes |
| `GET`, `POST` | `/api/v1/account/totp/setup` | Initialize TOTP enrollment secret and challenge |
| `GET`, `POST` | `/auth/complete-profile` | GET /auth/complete-profile |
| `POST` | `/auth/complete-profile/send-otp` | POST /auth/complete-profile/send-otp |
| `POST` | `/auth/complete-profile/verify-otp` | POST /auth/complete-profile/verify-otp |
| `GET` | `/auth/gateway` | GET /auth/gateway |
| `POST` | `/auth/login` | POST /auth/login |
| `GET` | `/auth/login/{provider}` | GET /auth/login/{provider} |
| `POST` | `/auth/passkey/login` | POST /auth/passkey/login |
| `POST` | `/auth/passkey/options` | POST /auth/passkey/options |
| `GET` | `/auth/social/callback` | GET /auth/social/callback |
| `GET` | `/auth/social/providers` | GET /auth/social/providers |
| `GET` | `/auth/social/redirect` | GET /auth/social/redirect |
| `GET` | `/auth/ui` | GET /auth/ui |
| `GET` | `/oauth/authorize` | GET /oauth/authorize |
| `GET` | `/oauth/consent` | GET /oauth/consent |
| `POST` | `/oauth/revoke` | POST /oauth/revoke |
| `POST` | `/oauth/token` | POST /oauth/token |
| `GET`, `POST` | `/oauth/userinfo` | GET /oauth/userinfo |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `oauth_app_limit_reached` | User already owns the maximum **10** OAuth2 apps enforced by migration `0082`. Delete an unused app first. |
| `identity_mfa_unavailable` | Signing in as `system_admin` requires a pre-enrolled WebAuthn Passkey (`novus-panel bootstrap-passkey <NID>`). |
| External `GET https://id.domain.com/health` returns 404 | Expected security control — query `http://127.0.0.1:18086/health` locally over SSH instead. |
| Lost admin password | Run `novus-id recover-panel-password NID-0000000` on the host with local Unix socket `/var/run/postgresql:5432`. |

## 7. Known Caveats

- Release archive `releases/novus-id/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- Nested legacy manifest `src/Backend/Modules/NovusId/module.json` still declares `version: 0.1.0` (`beta`).
- Duplicate Vue components exist between `src/Backend/Modules/NovusId/Resources/js/` and `src/Frontend/NovusId/`.
- Permission names in `module.json` use colon syntax (`auth:login`, `auth:users:read`, `auth:sessions:write`) instead of `platform.*`.

## 8. Related Guides

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
- `panel-core/docs/manual/system/novus_id.md`
