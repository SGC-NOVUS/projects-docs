---
id: module-security-public
cluster: novus-os
category: modules-modules-security
order: 20
status: active
version: 1.0.0
title: Security Hub, Auth, Firewall & Master Key — Public Summary
description: Unifies platform security controls (UFW firewall, Fail2Ban jails/unbans,
  SSH config inspection, Security Entrance, Master Key health/initialization/recovery,
  Cloudflare KMS...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/public.en.md
managed_by: sync_private_docs
---
# Security Hub, Auth, Firewall & Master Key

- **Module ID:** `security`
- **Status:** Active (Go control-plane)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 54 paths (55 operations)

## Summary

Unifies platform security controls (UFW firewall, Fail2Ban jails/unbans, SSH config inspection, Security Entrance, Master Key health/initialization/recovery, Cloudflare KMS deployment, secrets rotation) together with panel-local login, TOTP MFA, WebAuthn Passkeys, API keys, social auth, and OIDC SSO client callbacks.

## Capabilities

- Inspect/manage node UFW firewall rules and enable/disable state (`/api/security/firewall/*`).
- List Fail2Ban jails, status, and unban IPs (`/api/security/fail2ban/*`).
- View SSH config (`/ssh/config`), manage Security Entrance (`/entrance`, `/entrance/save`), and check 2FA status (`/2fa/*`).
- Monitor Security Hub (`/hub`), Master Key health/init/recovery key, Cloudflare KMS deploy, and secrets rotation (`/secrets/rotate`).
- Handle panel login, TOTP, WebAuthn Passkeys, API keys, social providers, and OIDC SSO start/callback/MFA (`/api/auth/*`, `GET /api/client/account`).

## Current Limitations & Caveats

- `modules/security/docs/legacy/` contains two historical Russian Markdown files (excluded from public export by `projects-docs`).
- TPM2 sealing (`tier3_tpm2_hardware_sealing`) referenced in legacy PHP classes is **not implemented** in `novus-installer` Go bootstrap.

## Permissions

- `platform.security.read`
- `platform.security.manage`
