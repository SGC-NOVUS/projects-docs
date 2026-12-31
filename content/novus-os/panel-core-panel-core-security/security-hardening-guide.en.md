---
id: panel-core-hardening-guide
cluster: novus-os
category: panel-core-panel-core-security
order: 10
status: active
version: 0.12.1-dev
title: Security Hardening Guide
description: Production hardening checklist for novus-panel, novus-id, PostgreSQL
  18, Nginx, systemd, MFA/SSO, and secret backups.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/security/hardening_guide.md
managed_by: sync_private_docs
---
# Security Hardening Guide

Follow this checklist for every production **NOVUS-OS** deployment.

## 1. Identity & Access Controls

- **Enroll Passkeys & TOTP immediately** on `NID-0000000` (`global_admin`) and store recovery codes offline.
- **Separate daily operations from `system_admin`:** assign `viewer`, `operator`, `server_admin`, or `db_manager` for routine tasks; keep `system_admin` behind hardware WebAuthn Passkeys.
- **Enable enforced SSO where appropriate:** configure External OIDC under **Settings → Authentication** (`enforce_panel_login`) or set `NOVUS_SSO_ONLY=true`; retain a tested break-glass procedure for `?local=1`.
- **Restrict owned OAuth2 apps:** review user-created apps (`is_trusted = false`, max 10 per user) periodically if self-registration (`NOVUS_ID_REGISTRATION_ENABLED`) is open.

## 2. Network & Edge Hardening

- Keep `novus-panel` (`127.0.0.1:18087` / `:18080`) and `novus-id` (`127.0.0.1:18086`, loopback mandatory) behind Nginx TLS 1.2/1.3.
- Confirm Nginx enforces rate limits (`12r/m` on login/SSO/Passkey/recovery/TOTP, `120r/m` on `/oauth/token` & `/oauth/revoke`), disables access/error logs on SSO and `/ws/instances/`, sets `X-Robots-Tag: noindex, nofollow` on `id.domain.com`, and returns `404` on external `https://id.domain.com/health`.
- Restrict TCP `9443` (Agent gRPC) with firewall rules to trusted `novus-panel` egress IPs on remote nodes; enable `NOVUS_AGENT_GRPC_CLIENT_CA` (mTLS) on every paired node.
- Keep `novus-agent` HTTP listener bound strictly to `127.0.0.1:8080`.

## 3. Secrets & Systemd Isolation

- Never place `.env` files inside web roots or container mounts; keep `NOVUS_PANEL_ENV_FILE=/dev/null` in systemd.
- Verify restrictive permissions:
  - `/etc/novus/secrets/` (`0750 root:novus`)
  - `/etc/novus/secrets/novus-panel.env` (`0640 root:novus`)
  - `/etc/novus/secrets/novus-id.env` (`0640 root:novus_id`)
  - `/etc/novus/panel-go/node.kek` (`0600 novus:novus`)
  - `/etc/novus/id-go/active.pem` (`0600 novus_id:novus_id`)
  - `/etc/novus/agent.yaml` & `/etc/novus/novus-agent.env` (`0600`)
- Confirm `novus-panel.service` uses `ProtectSystem=strict`, `NoNewPrivileges`, and `LoadCredential=master.sealed:...`, and `novus-id.service` keeps an empty `CapabilityBoundingSet`.

## 4. Database Least Privilege

- Keep `novus_os`, `novus_id`, and `novus_sd` isolated on PostgreSQL 18 using `NOSUPERUSER NOCREATEDB NOCREATEROLE` roles.
- Never grant direct `INSERT`/`UPDATE`/`DELETE` on `oauth_clients` to the `novus_id` runtime role — rely on the `SECURITY DEFINER` functions added in migration `0082`.
- Keep optional customer databases (`PAYLOAD_DB_*` MariaDB) completely separated from control-plane databases.

## 5. Application-Level Controls

- Built-in global security headers, SSRF-hardened outbound HTTP client, SQL `LIKE` escaping, dummy-hash timing guard on login, and per-route rate limiting are enabled by default in Go (`2efa192`).
- Enable `NOVUS_LICENSE_ENFORCEMENT=on` when deploying licensed commercial environments.
- Schedule regular **Restore Drills** and off-host encrypted backups of `master.sealed`, `node.kek`, `active.pem`, internal mTLS CA, and `agent.yaml`.
