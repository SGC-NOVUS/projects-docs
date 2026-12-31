---
id: panel-core-public-overview
cluster: novus-os
category: panel-core-panel-core-general
order: 5
status: active
version: 0.12.1-dev
title: NOVUS-OS Control Panel Overview
description: Public product overview of the Go-based NOVUS-OS control plane, identity
  provider, security architecture, and module ecosystem.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/public.en.md
managed_by: sync_private_docs
---
# NOVUS-OS Control Panel

**NOVUS-OS** is a self-hosted infrastructure control platform built as a pure Go control plane (`novus-panel` + `novus-id`) paired with lightweight Go node agents (`novus-agent`) and an ephemeral Go bootstrapper (`novus-installer`).

## Key Capabilities

- **Single-pane browser control:** Manage Linux nodes, Docker servers and game servers, reverse-proxied websites and TLS certificates, PostgreSQL and MariaDB databases, files/VFS/cloud storage, automated backups with Restore Drills, scheduled tasks, monitoring probes, and browser PTY terminals.
- **Enterprise identity (`novus-id`):** Standalone OIDC / OAuth 2.0 provider supporting RS256, PKCE S256, WebAuthn Passkeys, TOTP 2FA with recovery codes, dynamic external OIDC SSO with hot-reload, and self-service owned OAuth2 applications.
- **Role-based & scoped access:** 7 seeded system roles (`viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin`) plus dynamic OIM policies and step-up MFA (`423 step_up_required`).
- **Defense-in-depth:** Mandatory TLS 1.3 / mTLS gRPC between Panel and Agent, HMAC-SHA256 request signing, replay protection, hardware-bound `master.sealed` key storage, systemd sandboxing, and zero tenant access to host secrets.
- **Modern embedded UI:** Vue 3.5 / Vite 8 / Tailwind CSS 4.3 SPA/PWA with Light/Dark themes and `en`/`ru`/`uk` localization.

## Runtime Requirements

- **Server OS:** Ubuntu `22.04`–`26.10` or Debian `12`–`13` (`amd64` / `arm64`)
- **Database:** PostgreSQL `18` (control-plane databases `novus_os`, `novus_id`, `novus_sd`); optional MariaDB `11.4+` for customer databases
- **Reverse Proxy:** Nginx `1.27+` with TLS 1.2/1.3
- **Runtime:** No PHP or Node.js runtime is required on production hosts (Node.js 26 is build-time only)

For deployment, see [Getting Started](getting-started/README.md).
