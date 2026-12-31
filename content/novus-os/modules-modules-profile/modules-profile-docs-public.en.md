---
id: module-profile-public
cluster: novus-os
category: modules-modules-profile
order: 20
status: active
version: 1.0.0
title: Operator Profile, Passkeys, API Keys & SSH Keys — Public Summary
description: Personal account workspace inside the panel (`/profile`) for updating
  display metadata, avatar, username, password, active sessions, linked social identities,
  connected SSO...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/public.en.md
managed_by: sync_private_docs
---
# Operator Profile, Passkeys, API Keys & SSH Keys

- **Module ID:** `profile`
- **Status:** Active (Go control-plane)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 17 paths (18 operations)

## Summary

Personal account workspace inside the panel (`/profile`) for updating display metadata, avatar, username, password, active sessions, linked social identities, connected SSO services, Steam API key, client SSH keys, API keys (`GoAPIKeys.vue`), and WebAuthn Passkeys (`GoPasskeys.vue`).

## Capabilities

- Update profile fields, username, password, avatar (`avatar`, `avatar/clear`), and optional Steam API key (`steam/api-key`, `steam/api-key/clear`).
- Inspect active sessions and revoke a single session or all other sessions (`sessions/revoke`, `sessions/revoke-others`).
- Manage linked social identities (`social/unlink`) and authorized SSO services (`sso/services`, `sso/services/revoke`).
- Generate, list, add, and delete personal SSH public keys (`/api/client/account/ssh-keys*`).
- Enroll and revoke WebAuthn Passkeys (`GoPasskeys.vue`) and scoped API keys (`GoAPIKeys.vue`).

## Current Limitations & Caveats

- `/api/client/account` is mapped to the `security` module OpenAPI slice (owned by `security/delivery/http/api_keys.go`), while SSH key paths under `/api/client/account/ssh-keys*` belong to `profile`.

## Permissions

- `platform.profile.read`
- `platform.profile.manage`
