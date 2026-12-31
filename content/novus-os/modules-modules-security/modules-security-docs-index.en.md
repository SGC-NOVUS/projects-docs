---
id: module-security-index
cluster: novus-os
category: modules-modules-security
order: 10
status: active
version: 1.0.0
title: Security Hub, Auth, Firewall & Master Key
description: Unifies platform security controls (UFW firewall, Fail2Ban jails/unbans,
  SSH config inspection, Security Entrance, Master Key health/initialization/recovery,
  Cloudflare KMS...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/index.md
managed_by: sync_private_docs
---
# Security Hub, Auth, Firewall & Master Key

> **Status:** Active (Go control-plane) · **Module ID:** `security` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Unifies platform security controls (UFW firewall, Fail2Ban jails/unbans, SSH config inspection, Security Entrance, Master Key health/initialization/recovery, Cloudflare KMS deployment, secrets rotation) together with panel-local login, TOTP MFA, WebAuthn Passkeys, API keys, social auth, and OIDC SSO client callbacks.

## Key Capabilities

- Inspect/manage node UFW firewall rules and enable/disable state (`/api/security/firewall/*`).
- List Fail2Ban jails, status, and unban IPs (`/api/security/fail2ban/*`).
- View SSH config (`/ssh/config`), manage Security Entrance (`/entrance`, `/entrance/save`), and check 2FA status (`/2fa/*`).
- Monitor Security Hub (`/hub`), Master Key health/init/recovery key, Cloudflare KMS deploy, and secrets rotation (`/secrets/rotate`).
- Handle panel login, TOTP, WebAuthn Passkeys, API keys, social providers, and OIDC SSO start/callback/MFA (`/api/auth/*`, `GET /api/client/account`).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 54 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (54 paths, 55 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/administration.md`
- `panel-core/docs/security/hardening_guide.md`
- `panel-core/docs/operators/key-and-cert-rotation.md`
