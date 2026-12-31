---
id: panel-core-getting-started
cluster: novus-os
category: panel-core-panel-core-getting-started
order: 10
status: active
version: 0.12.1-dev
title: Getting Started with NOVUS-OS
description: From fresh installation to first sign-in, Passkey enrollment, local node
  verification, and role-based onboarding in NOVUS-OS.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/getting-started/README.md
managed_by: sync_private_docs
---
# Getting Started with NOVUS-OS

This guide covers your first 15 minutes with **NOVUS-OS `0.12.1-dev`** after deployment.

## 1. Install the Platform

If you have not deployed the server yet, run **`novus-installer` (`v0.2.4-dev`)** on a clean Ubuntu `22.04`–`26.10` or Debian `12`–`13` host (see `installer/docs/GETTING_STARTED.md`). It installs and wires:

- `novus-panel` (`https://panel.domain.com`)
- `novus-id` (`https://id.domain.com`)
- Local `novus-agent` (`127.0.0.1:9443`, pre-paired over ECDSA P-256 mTLS)
- PostgreSQL 18 (`novus_os`, `novus_id`, `novus_sd`)
- Initial administrator **`NID-0000000`** with role **`global_admin`**

## 2. First Sign-In

1. Open `https://panel.domain.com` in your browser.
2. Enter **`NID-0000000`** (or the email address set in the installer) and your bootstrap password from `novus-credentials.txt`.
3. Select your preferred interface language (`EN`, `RU`, or `UK`) and theme mode (Light or Dark) from the top bar.

## 3. Secure Your Administrator Account Immediately

Before creating workloads or inviting users:

1. Open **Profile** (top-right user icon) → **Security**.
2. Enroll a **TOTP authenticator app** and download/store your **recovery codes** offline.
3. Register at least one **WebAuthn Passkey** (hardware key or platform authenticator). *(Required before using the `system_admin` role.)*
4. Confirm active sessions look expected and revoke any leftover test sessions.

## 4. Post-Install Administrator Verification

1. **Infrastructure → Nodes:** verify the local node (`127.0.0.1:9443`) reports `online` and sealed credentials.
2. **Administration → Settings:** review platform name/branding, SMTP mail gateway, External vs Own IdP (`sso_external`), and backup retention defaults.
3. **Administration → Security:** confirm rate limits, audit logging, and license status (`NOVUS_LICENSE_ENFORCEMENT` defaults to `off`).
4. **Off-host secret backup:** store encrypted copies of `master.sealed`, `node.kek`, `active.pem`, internal mTLS CA, and `agent.yaml` (see [Hardening Guide](../security/hardening_guide.md)).
5. **Test a backup:** create a first backup plan under **Resources → Backups** and run a Restore Drill.

## 5. Next Steps by Role

- **Regular users / clients:** [Account & NOVUS•ID](../user/account-and-auth.md)
- **Operators / scoped admins:** [Infrastructure Workflows](../user/infrastructure-workflows.md) and [Resources Workflows](../user/resources-workflows.md)
- **Platform admins / SREs:** [Administration](../user/administration.md) and [Operators Runbooks](../operators/README.md)
- **End-to-end tutorials:** [End-to-End Journeys](../user/end-to-end-journeys.md)
