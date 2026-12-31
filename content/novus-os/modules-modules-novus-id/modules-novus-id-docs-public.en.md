---
id: module-novus-id-public
cluster: novus-os
category: modules-modules-novus-id
order: 20
status: active-standalone
version: 1.1.0
title: NOVUS•ID SSO & OIDC Provider — Public Summary
description: Standalone OpenID Connect / OAuth 2.0 Identity Provider (`https://id.domain.com`,
  loopback `127.0.0.1:18086`) signing RS256 JWTs with PKCE S256, WebAuthn Passkeys,
  TOTP 2FA...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/public.en.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO & OIDC Provider

- **Module ID:** `novus-id`
- **Status:** Active (standalone Go binary `novus-id` + `novusidadmin`)
- **Version:** `1.1.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 71 paths (79 operations)

## Summary

Standalone OpenID Connect / OAuth 2.0 Identity Provider (`https://id.domain.com`, loopback `127.0.0.1:18086`) signing RS256 JWTs with PKCE S256, WebAuthn Passkeys, TOTP 2FA, social account linking, self-service Account Portal, and user-owned OAuth2 apps (`0082`, max 10 apps, `is_trusted=false`).

## Capabilities

- OIDC Discovery & JWKS (`/.well-known/openid-configuration`, `/.well-known/jwks.json`).
- OAuth 2.0 / OIDC flows (`/oauth/{authorize,consent,token,userinfo,revoke,logout}`) enforcing Authorization Code + PKCE `S256`.
- Hosted Auth UI (`/login`, `/register` gated by `NOVUS_ID_REGISTRATION_ENABLED`, `/auth/passkey/*`, `/auth/social/*`, `/auth/complete-profile/*`, `/auth/recovery/*`).
- Self-service Account Portal (`/account` & `/api/v1/account/*`): profile, avatar, language/theme, password, TOTP, recovery codes, Passkeys, sessions, linked apps, and owned OAuth2 apps (`/api/v1/account/oauth-apps*`).
- Admin management in Panel (`/api/novusid/admin/*`, `/api/sso/*`): Own IdP vs External OIDC (`sso_external` hot-reload), trusted clients, mail gateways, audit/session revocation, and one-click TLS/Nginx provisioning.

## Current Limitations & Caveats

- Release archive `releases/novus-id/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- Nested legacy manifest `src/Backend/Modules/NovusId/module.json` still declares `version: 0.1.0` (`beta`).
- Duplicate Vue components exist between `src/Backend/Modules/NovusId/Resources/js/` and `src/Frontend/NovusId/`.
- Permission names in `module.json` use colon syntax (`auth:login`, `auth:users:read`, `auth:sessions:write`) instead of `platform.*`.

## Permissions

- `auth:login`
- `auth:users:read`
- `auth:sessions:write`
