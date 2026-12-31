---
id: manual-system-novus-id
cluster: novus-os
category: panel-core-panel-core-manual
order: 90
status: active
version: 0.12.1-dev
title: NOVUS•ID Operational Summary
description: Ground-truth operational summary of standalone Go novus-id (OIDC/OAuth2,
  RS256, PKCE S256, Passkeys, TOTP, owned OAuth2 apps 0082) and panel novusidadmin
  integration.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/system/novus_id.md
managed_by: sync_private_docs
---
# NOVUS•ID Operational Summary

**NOVUS•ID** is the unified identity, SSO, MFA, and OAuth 2.0 / OpenID Connect provider for NOVUS-OS, running as the standalone Go binary **`novus-id`** (`127.0.0.1:18086`, database **`novus_id`** on PostgreSQL 18) paired with panel admin routes in **`novus-panel`** (`internal/domains/novusidadmin`).

## 1. Core Data Surface (`novus_id` Database)

- Primary tables: `users`, `roles`, `permissions`, `role_permissions`, `role_inheritance`, `user_roles`, `user_sessions`, `user_audit`, `user_identities`, `user_authenticators`, `user_mfa_challenges`, `user_permissions`, `permission_orders`, `vfs_access_rules`, `oauth_clients` (`0002` + `0076` logos + `0082` `owner_user_id`), `nomenclature_sequences`, and `nomenclature_counters` (`0015`–`0018`).
- Runtime migration ownership: `database/migrations_pg/0003_novus_id_runtime_pg18.sql`, `0014_novus_id_iam_vfs_baseline_pg18.sql`, `0029`, `0042`, `0076`, and `0082_novus_id_oauth_clients_owner_pg18.sql`.
- Least-privilege boundary: runtime role `novus_id` is **SELECT-only** on `oauth_clients`; self-service app mutations execute through four `SECURITY DEFINER` functions (`novus_id_{create,update,rotate,delete}_owned_oauth_client`).

## 2. Protocol & Session Contract

- **Signing & PKCE:** `RS256` (`/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) + `PKCE S256`.
- **Token lifetimes:** auth code `2m`, access token `5m`, refresh token `24h`.
- **Scopes:** `openid`, `profile`, `email`, `account.manage`.
- **Grants:** `authorization_code`, `refresh_token`, `client_credentials`.
- **Session cookies:** `__Host-novus_id_session` (Account Portal) and `__Host-novus-session` (Panel — legacy `sgc_sso` retired).
- **Social callback URL:** `https://id.domain.com/auth/social/callback` (supports `telegram`, `steam`, `google`, `discord`, `github`, `microsoft`, `gitlab`, `apple`, `custom_oidc`).
- **System trusted clients seeded (`0002`):** `novus-panel`, `novus-life`.
- **User-owned apps (`0082`):** `nid_app_` + 24 hex, `nsec_` + 48 hex (bcrypt cost 10), max `10` per user (`oauth_app_limit_reached`), max `8` HTTPS-only redirect URIs (no userinfo/`#fragment`, max `512` chars), fixed `confidential`, `is_trusted = false`.

## 3. Public Nomenclature (`identity.nid`)

- Internal primary keys are **UUIDv7**; external user IDs use **`NID-`** + 7 digits.
- `novus-installer` `v0.2.4-dev+` always reserves **`NID-0000000`** for the initial `global_admin`.

## 4. Security & Troubleshooting

- External `GET https://id.domain.com/health` returns `404` via Nginx; check `http://127.0.0.1:18086/health` locally.
- `system_admin` strictly requires an enrolled WebAuthn Passkey (`identity_mfa_unavailable`).
- Password recovery CLI: `novus-id recover-panel-password NID-0000000` (requires local Unix socket `/var/run/postgresql:5432`).
- For exhaustive user flows and every `/api/v1/account/*` endpoint, see [Account, NOVUS•ID & Authentication](../../user/account-and-auth.md) and [Authentication Reference](../../api-reference/authentication.md).
