---
id: module-novus-id-index
cluster: novus-os
category: modules-modules-novus-id
order: 10
status: active-standalone
version: 1.1.0
title: NOVUS•ID SSO & OIDC Provider
description: Standalone OpenID Connect / OAuth 2.0 Identity Provider (`https://id.domain.com`,
  loopback `127.0.0.1:18086`) signing RS256 JWTs with PKCE S256, WebAuthn Passkeys,
  TOTP 2FA...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/index.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO & OIDC Provider

> **Status:** Active (standalone Go binary `novus-id` + `novusidadmin`) · **Module ID:** `novus-id` · **Disk Version:** `1.1.0` · **Registry Version:** `1.0.0`

Standalone OpenID Connect / OAuth 2.0 Identity Provider (`https://id.domain.com`, loopback `127.0.0.1:18086`) signing RS256 JWTs with PKCE S256, WebAuthn Passkeys, TOTP 2FA, social account linking, self-service Account Portal, and user-owned OAuth2 apps (`0082`, max 10 apps, `is_trusted=false`).

## Key Capabilities

- OIDC Discovery & JWKS (`/.well-known/openid-configuration`, `/.well-known/jwks.json`).
- OAuth 2.0 / OIDC flows (`/oauth/{authorize,consent,token,userinfo,revoke,logout}`) enforcing Authorization Code + PKCE `S256`.
- Hosted Auth UI (`/login`, `/register` gated by `NOVUS_ID_REGISTRATION_ENABLED`, `/auth/passkey/*`, `/auth/social/*`, `/auth/complete-profile/*`, `/auth/recovery/*`).
- Self-service Account Portal (`/account` & `/api/v1/account/*`): profile, avatar, language/theme, password, TOTP, recovery codes, Passkeys, sessions, linked apps, and owned OAuth2 apps (`/api/v1/account/oauth-apps*`).
- Admin management in Panel (`/api/novusid/admin/*`, `/api/sso/*`): Own IdP vs External OIDC (`sso_external` hot-reload), trusted clients, mail gateways, audit/session revocation, and one-click TLS/Nginx provisioning.

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 71 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (71 paths, 79 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
- `panel-core/docs/manual/system/novus_id.md`
