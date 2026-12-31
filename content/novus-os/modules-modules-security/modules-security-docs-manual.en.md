---
id: module-security-manual
cluster: novus-os
category: modules-modules-security
order: 40
status: active
version: 1.0.0
title: Security Hub, Auth, Firewall & Master Key — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module security.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/manual.md
managed_by: sync_private_docs
---
# Security Hub, Auth, Firewall & Master Key — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `security` · **Version:** `1.0.0`

## 1. Overview

Unifies platform security controls (UFW firewall, Fail2Ban jails/unbans, SSH config inspection, Security Entrance, Master Key health/initialization/recovery, Cloudflare KMS deployment, secrets rotation) together with panel-local login, TOTP MFA, WebAuthn Passkeys, API keys, social auth, and OIDC SSO client callbacks.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `security.hub.view`
- `security.hub.rotate`
- `security.firewall.manage`
- `security.ssh.manage`
- `platform.api_token.reveal` (critical)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.security.read`
- `platform.security.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Review firewall & Fail2Ban:** Open **Administration -> Security**, confirm port `9443/tcp` is restricted to trusted Panel IPs and SSH (`22/tcp`) is protected by Fail2Ban.
2. **Check Master Key health:** Verify **Security Hub** reports `master.sealed` healthy and keep an encrypted off-host backup before any VM migration or hardware change.
3. **Rotate secrets safely:** Follow `panel-core/docs/operators/key-and-cert-rotation.md` before invoking `/api/security/secrets/rotate` or `novus-panel rotate-master-key`.

## 4. Environment & Runtime Controls

- `NOVUS_MASTER_KEY_HYBRID_SEALED_PATH`
- `NOVUS_PANEL_JWT_SECRET`
- `NOVUS_SSO_ISSUER`
- `NOVUS_SSO_ONLY`
- `NOVUS_LICENSE_ENFORCEMENT`

## 5. Active Control-Plane Endpoints (54 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/auth/api-keys` | GET /api/auth/api-keys |
| `POST` | `/api/auth/api-keys/delete` | POST /api/auth/api-keys/delete |
| `POST` | `/api/auth/api-keys/generate` | POST /api/auth/api-keys/generate |
| `POST` | `/api/auth/api-keys/revoke` | POST /api/auth/api-keys/revoke |
| `POST` | `/api/auth/login` | Sign in to the panel |
| `GET` | `/api/auth/login/{provider}` | GET /api/auth/login/{provider} |
| `POST` | `/api/auth/logout` | Clear browser session |
| `GET` | `/api/auth/me` | Read the current session user |
| `POST` | `/api/auth/mfa/challenge` | POST /api/auth/mfa/challenge |
| `POST` | `/api/auth/mfa/enroll` | POST /api/auth/mfa/enroll |
| `GET` | `/api/auth/mfa/profile` | GET /api/auth/mfa/profile |
| `POST` | `/api/auth/mfa/register` | POST /api/auth/mfa/register |
| `POST` | `/api/auth/mfa/remove` | POST /api/auth/mfa/remove |
| `POST` | `/api/auth/mfa/verify` | POST /api/auth/mfa/verify |
| `POST` | `/api/auth/panel/login` | POST /api/auth/panel/login |
| `GET` | `/api/auth/panel/me` | GET /api/auth/panel/me |
| `POST` | `/api/auth/panel/totp/verify` | POST /api/auth/panel/totp/verify |
| `POST` | `/api/auth/passkeys/list` | List active Go passkeys for the current account |
| `POST` | `/api/auth/passkeys/login` | Sign in with a passkey and TOTP |
| `POST` | `/api/auth/passkeys/login/options` | Begin passkey sign-in |
| `POST` | `/api/auth/passkeys/register` | Complete Go passkey registration |
| `POST` | `/api/auth/passkeys/register/options` | Begin Go passkey registration |
| `POST` | `/api/auth/passkeys/revoke` | Revoke a Go passkey owned by the current account |
| `POST` | `/api/auth/passkeys/verify` | Verify a registered passkey in the current session |
| `POST` | `/api/auth/passkeys/verify/options` | Begin passkey verification for the current session |
| `POST` | `/api/auth/password` | POST /api/auth/password |
| `GET` | `/api/auth/permissions-manifest` | GET /api/auth/permissions-manifest |
| `GET` | `/api/auth/social/callback` | GET /api/auth/social/callback |
| `GET` | `/api/auth/social/providers` | GET /api/auth/social/providers |
| `GET` | `/api/auth/social/redirect` | GET /api/auth/social/redirect |
| `POST` | `/api/auth/social/unlink` | POST /api/auth/social/unlink |
| `GET`, `POST` | `/api/auth/sso/callback` | GET /api/auth/sso/callback |
| `POST` | `/api/auth/sso/mfa` | Complete panel local 2FA challenge after NOVUS-ID SSO callback |
| `GET` | `/api/auth/sso/start` | GET /api/auth/sso/start |
| `GET` | `/api/client/account` | Read the account bound to a Go API key |
| `POST` | `/api/security/2fa/callback` | POST /api/security/2fa/callback |
| `GET` | `/api/security/2fa/status` | GET /api/security/2fa/status |
| `GET` | `/api/security/entrance` | GET /api/security/entrance |
| `POST` | `/api/security/entrance/save` | POST /api/security/entrance/save |
| `GET` | `/api/security/fail2ban/jails` | GET /api/security/fail2ban/jails |
| `GET` | `/api/security/fail2ban/status` | GET /api/security/fail2ban/status |
| `POST` | `/api/security/fail2ban/unban` | POST /api/security/fail2ban/unban |
| `POST` | `/api/security/firewall/add` | POST /api/security/firewall/add |
| `POST` | `/api/security/firewall/disable` | POST /api/security/firewall/disable |
| `POST` | `/api/security/firewall/enable` | POST /api/security/firewall/enable |
| `POST` | `/api/security/firewall/remove` | POST /api/security/firewall/remove |
| `GET` | `/api/security/firewall/status` | GET /api/security/firewall/status |
| `GET` | `/api/security/hub` | GET /api/security/hub |
| `POST` | `/api/security/hub/cloudflare-kms/deploy` | POST /api/security/hub/cloudflare-kms/deploy |
| `POST` | `/api/security/hub/init-master-key` | POST /api/security/hub/init-master-key |
| `GET` | `/api/security/hub/master-key/health` | GET /api/security/hub/master-key/health |
| `POST` | `/api/security/hub/recovery-key` | POST /api/security/hub/recovery-key |
| `POST` | `/api/security/secrets/rotate` | POST /api/security/secrets/rotate |
| `GET` | `/api/security/ssh/config` | GET /api/security/ssh/config |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `master.sealed` fails to unseal after VM migration | Hardware binding `SHA-256(machine_id + primary_mac)` changed. Restore the original `machine-id`/MAC or re-seal from offline backup using `novus-panel rotate-master-key`. |
| `423 step_up_required` on security action | Complete the TOTP verification prompt and retry within the step-up window. |
| `sso_unavailable` or redirect loop | Navigate to `https://panel.domain.com/login?local=1` to bypass SSO enforcement and inspect `sso_external` settings. |

## 7. Known Caveats

- `modules/security/docs/legacy/` contains two historical Russian Markdown files (excluded from public export by `projects-docs`).
- TPM2 sealing (`tier3_tpm2_hardware_sealing`) referenced in legacy PHP classes is **not implemented** in `novus-installer` Go bootstrap.

## 8. Related Guides

- `panel-core/docs/user/administration.md`
- `panel-core/docs/security/hardening_guide.md`
- `panel-core/docs/operators/key-and-cert-rotation.md`
