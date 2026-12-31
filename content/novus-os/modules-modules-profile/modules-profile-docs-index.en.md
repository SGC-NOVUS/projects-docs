---
id: module-profile-index
cluster: novus-os
category: modules-modules-profile
order: 10
status: active
version: 1.0.0
title: Operator Profile, Passkeys, API Keys & SSH Keys
description: Personal account workspace inside the panel (`/profile`) for updating
  display metadata, avatar, username, password, active sessions, linked social identities,
  connected SSO...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/index.md
managed_by: sync_private_docs
---
# Operator Profile, Passkeys, API Keys & SSH Keys

> **Status:** Active (Go control-plane) · **Module ID:** `profile` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Personal account workspace inside the panel (`/profile`) for updating display metadata, avatar, username, password, active sessions, linked social identities, connected SSO services, Steam API key, client SSH keys, API keys (`GoAPIKeys.vue`), and WebAuthn Passkeys (`GoPasskeys.vue`).

## Key Capabilities

- Update profile fields, username, password, avatar (`avatar`, `avatar/clear`), and optional Steam API key (`steam/api-key`, `steam/api-key/clear`).
- Inspect active sessions and revoke a single session or all other sessions (`sessions/revoke`, `sessions/revoke-others`).
- Manage linked social identities (`social/unlink`) and authorized SSO services (`sso/services`, `sso/services/revoke`).
- Generate, list, add, and delete personal SSH public keys (`/api/client/account/ssh-keys*`).
- Enroll and revoke WebAuthn Passkeys (`GoPasskeys.vue`) and scoped API keys (`GoAPIKeys.vue`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 17 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (17 paths, 18 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
