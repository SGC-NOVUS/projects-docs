---
id: panel-core-troubleshooting
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 30
status: active
version: 0.12.1-dev
title: Troubleshooting & Complete Error Code Registry
description: Exhaustive symptom-based triage playbooks and real Go JSON error-code
  catalog covering all 22 panel-core Go domains, novus-id, novus-agent, novus-installer,
  and PostgreSQL 18.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/TROUBLESHOOTING.md
managed_by: sync_private_docs
---
# Troubleshooting & Complete Error Code Registry

This registry catalogs the **real JSON error codes** returned directly by `panel-core/core-go/internal/`, `novus-id`, `agent-core`, and `novus-installer`, paired with root causes and exact recovery commands.

---

## 1. First-Response Triage Commands

```bash
# 1. Service state
sudo systemctl status novus-panel novus-id novus-agent nginx postgresql --no-pager

# 2. Local health endpoints (use loopback; id.domain.com/health intentionally returns 404 via Nginx)
curl -sfS -H "Host: panel.domain.com" http://127.0.0.1:18087/api/health
curl -sfS http://127.0.0.1:18086/health
curl -sfS http://127.0.0.1:8080/api/v1/health

# 3. Validate configs without starting listeners
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) /usr/local/bin/novus-panel --check
sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) /usr/local/bin/novus-id --check
sudo nginx -t

# 4. Recent structured logs (includes background_worker_* events)
sudo journalctl -u novus-panel -u novus-id -u novus-agent -n 150 --no-pager

# 5. NTP clock skew (HMAC window default ±15s)
timedatectl status

# 6. Probe gRPC TLS / mTLS / HMAC signing directly
novus-grpc-probe -endpoint node1.domain.com:9443 -panel-uuid <PANEL_UUID> -master-secret <SECRET> -node-uuid <NODE_UUID> -mode health
```

---

## 2. Cross-Domain HTTP & Auth Codes

| Error Code | HTTP | Meaning & Fix |
| --- | :---: | --- |
| `invalid_json` | `400` | Request body is malformed JSON or violated strict field parsing (`DisallowUnknownFields`). |
| `method_not_allowed` | `405` | Wrong HTTP verb for the registered Go mux route. |
| `panel_token_required` / `invalid_panel_token` | `401` | Missing, expired, or invalid `__Host-novus-session` cookie or Bearer API key. Sign in again at `/login`. |
| `permission_denied` / `forbidden` | `403` | Authenticated user lacks required permission key (check `0014`/`0029`/`0042` grants; note `db_manager` and `platform.registry.*` start without direct grants). |
| `step_up_required` | `423` | Sensitive action requires fresh 6-digit TOTP verification. Complete the step-up modal (`POST /api/auth/mfa/verify`) and retry. |
| `identity_authorization_unavailable` / `panel_auth_unavailable` | `503` | Auth/IAM DB or service dependency unreachable; inspect `postgresql.service` and `novus_id` DSN. |
| `database_unavailable` | `503` | PostgreSQL 18 connection failed; check `systemctl status postgresql` and DSN credentials. |
| `not_found` | `404` | Route or target resource ID does not exist (also returned for deferred v1.1 `bots`/`loader`/`matrices` paths). |

---

## 3. Complete Go Domain Error Code Catalog

### `security` & Panel Auth
| Code(s) | Cause & Resolution |
| --- | --- |
| `api_key_browser_session_required` | Creating/managing API keys requires an interactive browser session (not another API key). |
| `api_key_generate_failed` / `api_key_not_found` / `api_key_required` | Check DB connectivity, verify key ID exists and hasn't been revoked, or pass `Authorization: Bearer <KEY>`. |
| `auth_origin_denied` | Request `Origin` header does not match allowed panel origin. |
| `cloudflare_kms_deploy_failed` | Verify Cloudflare API token scopes and account ID under Settings → Security. |
| `invalid_credentials` / `invalid_totp_secret` / `mfa_type_required` | Verify login/password (dummy-hash timing guard active), TOTP secret format, and `type: "totp"`. |
| `rate_limited` | Brute-force/rate limit triggered; wait for window decay or inspect Nginx / `settings` security entrance bounds. |
| `sso_unavailable` | External OIDC issuer unreachable or discovery invalid. Use **`https://panel.domain.com/login?local=1`** for emergency local access and probe `/api/novusid/admin/external/probe`. |
| `identity_mfa_unavailable` | Attempting `system_admin` sign-in without an enrolled WebAuthn Passkey. Enroll via `novus-panel bootstrap-passkey <NID>` or use `global_admin` for initial onboarding. |

### `novusid` (Standalone OIDC Provider & Account Portal)
| Code(s) | Cause & Resolution |
| --- | --- |
| `oauth_app_limit_reached` | User reached the **`10`** owned OAuth2 app quota (`0082`). Delete unused apps under Account Portal → OAuth Apps. |
| `oauth_app_name_required` / `oauth_app_not_found` / `oauth_app_redirect_invalid` | Name max `120` runes; redirect URIs max `8`, **HTTPS-only**, max `512` chars, no userinfo or `#fragment`. |
| `cannot_unlink_last_method` | Cannot unlink the last remaining login method (add password/Passkey/another provider first). |
| `password_too_short` | Account Portal password must be **`12–72` bytes**. |
| `passkey_origin_mismatch` / `passkey_rpid_mismatch` | Verify `NOVUS_ID_PASSKEY_ORIGIN` matches `https://id.domain.com` exactly (no trailing slash). |
| `passkey_challenge_invalid` / `passkey_credential_not_found` / `passkey_failed` / `passkey_unavailable` | Retry registration/login; ensure browser supports WebAuthn over HTTPS. |
| `otp_invalid` / `otp_not_found` / `otp_not_verified` / `recovery_token_invalid` | OTP expired or mistyped; check mail gateway delivery (`mail_delivery_failed` / `mail_gateway_not_configured`). |
| `registration_disabled` | `NOVUS_ID_REGISTRATION_ENABLED` is `false` (expected on closed installations). |
| `social_already_linked` / `social_callback_invalid` / `social_state_invalid` / `social_token_exchange_failed` | Verify provider credentials and redirect URI `https://id.domain.com/auth/social/callback`. |
| `telegram_credentials_missing` / `telegram_hmac_invalid` | Configure `bot_token` (or `client_id` + `client_secret`) and check system clock accuracy. |
| `ownership_mfa_required` / `ownership_proof_required` / `step_up_required` | Complete TOTP or recovery-code verification before password changes or sensitive updates. |
| `insufficient_scope` / `unauthorized_client` / `unsupported_grant_type` / `invalid_grant` | Check client `allowed_grant_types` (`authorization_code`, `refresh_token`, `client_credentials`) and `account.manage` scope; remember auth codes expire after **`2m`**. |

### `novusidadmin` (Panel Admin UI for NOVUS•ID & External SSO)
| Code(s) | Cause & Resolution |
| --- | --- |
| `csrf_origin_mismatch` | Send mutations from the matching panel origin (`https://panel.domain.com`). |
| `cannot_delete_system_client` | Seeded system clients (`novus-panel`, `novus-life`) are protected from deletion. |
| `redirect_uris_limit_exceeded` / `invalid_redirect_uri` / `invalid_grant_type` / `invalid_scope` | Correct client OAuth2 metadata (`ClientEditorModal.vue`). |
| `logo_ssrf_blocked` / `logo_too_large` / `logo_unsupported_mime` / `logo_svg_unsafe` / `logo_fetch_failed` | Upload safe `png`/`jpeg`/`webp`/`svg+xml`/`x-icon` directly; remote URL fetches reject private/loopback IPs and unsafe SVG markup. |
| `sso_issuer_invalid` / `issuer_domain_required` / `external_sso_*` | Verify valid HTTPS issuer URL and run `/api/novusid/admin/external/probe`. |
| `mail_gateway_not_configured` / `smtp_config_incomplete` / `resend_api_key_invalid` / `mail_test_failed` | Complete all SMTP host/port/TLS/auth fields or supply a valid Resend key and re-test. |

### `agents`, `instances`, `networkchannels`, `transport` & `terminal`
| Code(s) | Cause & Resolution |
| --- | --- |
| `agent_contract_unavailable` | Agent unreachable, mTLS mismatch (`NOVUS_AGENT_GRPC_CLIENT_CA`), HMAC clock skew `>15s`, or missing RPC. Run `novus-grpc-probe` and check `timedatectl`. |
| `instance_transfer_assignment_conflict` | Concurrent transfer/assignment collision guarded by migration `0062` `SECURITY DEFINER` function. Wait for active transfer or inspect logs. |
| `instance_resource_quota_exceeded` | Lower requested CPU/RAM/disk/swap or raise node quota (`SettingsNodesTab.vue`). |
| `instance_node_not_eligible` / `instance_create_profile_unsupported` | Confirm target node is `online`, has Docker ready, and supports the chosen workload profile. |
| `instance_power_acknowledged_not_persisted` / `instance_reinstall_acknowledged_not_persisted` | Agent executed the action, but DB state write lagged/failed — check `postgresql.service` and `reinstall_worker` logs. |
| `reconciling` *(instance state)* | Instance mid-way through preserving reinstall or transfer. Check `journalctl -u novus-panel` and `<dirname(state)>/reinstall-receipts`. |
| `instance_transfer_*` | Confirm all 8 `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (agent) and `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (panel) flags are enabled (default `false`). |
| `swap_requires_primary_and_reserve` | Both a `primary` and a `reserve` network channel must be assigned to the instance before swapping. |
| `pty_instance_required` *(UI in `/terminal`)* | Standalone `/terminal` is a log viewer (`buildSocketUrl()` returns `null`). Open **`/dockers/servers/:id` → Console** (`InstanceConsole.vue`) for a live PTY. |
| `pty_origin_denied` | Add `https://panel.domain.com` to `NOVUS_PTY_ALLOWED_ORIGINS` on `novus-panel`. |
| `sftp_authorization_contract_unavailable` / `sftp_node_proof_invalid` | Verify node secret/pairing state and `NOVUS_AGENT_INGRESS_SIGNING_SECRET` (if set). |
| `ghcr_pat_not_configured` | Set GHCR pull credentials if deploying private container images. |
| `legacy_ipc_removed` (`410 Gone`, `agent-core`) | Caller hit retired HTTP IPC (`/ipc`, `/api/v1/ipc`); migrate to signed gRPC `novus.agent.v1`. |
| `unsupported_platform` (`agent-core`) | `UpdateAgent` supports `linux/amd64` and `linux/arm64` only. |
| `upload_https_listener_config_incomplete` (`agent-core`) | Configure all 4 `NOVUS_AGENT_UPLOAD_*` vars or unset all 4. |
| `upload_tls_key_permissions_insecure` (`agent-core`) | Run `chmod 0600 <NOVUS_AGENT_UPLOAD_TLS_KEY>` and restart `novus-agent`. |

### `databases` & `backups`
| Code(s) | Cause & Resolution |
| --- | --- |
| `database_restore_transfer_failed` / `database_migration_secure_channel_invalid` | Ensure **mTLS** (`NOVUS_AGENT_GRPC_CLIENT_CA`) is enabled on both panel and agent; verify disk space and Nginx `proxy_read_timeout 620s`. |
| `database_{create,drop,export,restore}_agent_unavailable` | Target node offline or missing `database.*` executor contract. |
| `target_db_engine_unsupported` / `target_host_invalid` / `target_ssh_user_invalid` | Check engine (`mariadb`/`postgres`) and target host/SSH username syntax. |
| `backup_restore_drill_unsupported_artifact` / `backup_restore_drill_payload_forbidden` | Ensure the selected `artifact_id` supports restore drills and omit disallowed override fields. |
| `backup_plan_source_not_dispatchable` | Verify source target still exists and target node advertises `backup.dispatch.durable.v1`. |
| `platform_backup_restore_required` | Caller lacks `platform.backup.restore` (direct on `admin`, inherited by `global_admin`/`system_admin`). |

### `users`, `iam`, `profile`, `settings`, `nomenclature`, `branding`, `scheduler`, `monitoring`, `ims` & `runtime`
| Code(s) | Cause & Resolution |
| --- | --- |
| `iam_system_role_protected` / `iam_policy_group_system_protected` | Built-in roles (7 seeded) and system policy groups cannot be modified or deleted. |
| `cannot_impersonate` / `impersonate_forbidden` | Target account or caller lacks impersonation permission ceiling. |
| `order_already_decided` | Access order was already provisioned or denied. |
| `cannot_unlink_last_login_method` / `username_taken` / `current_password_invalid` | Standard profile guards in `internal/domains/profile`. |
| `counter_value_would_repeat_id` (`409`) | Attempted to lower a nomenclature counter below an already-issued high-water mark (`0015`). Increase or leave unchanged. |
| `encrypted_setting_protected` / `settings_cipher_unavailable` / `settings_passphrase_invalid` | Encrypted settings require `master.sealed` loaded cleanly and a valid passphrase for export/import. |
| `branding_invalid_asset` / `branding_invalid_theme` | Upload safe asset `<= 3 MiB`; valid theme IDs contain `[a-z0-9_-]` (`themes.css` aliases `neon_blue`/`neon-blue` and `midnight`/`nebula`). |
| `scheduler_agent_contract_missing` | Set `NOVUS_AGENT_PANEL_URL` and shared secret/token on the agent node so `panel_command_worker` connects. |
| `unsupported_kind` *(monitoring)* | Valid probe kinds are strictly `http`, `tcp`, `ping`, `dns`, `a2s` (not `docker`). |
| `telegram_not_configured` / `telegram_delivery_failed` | Configure `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in Settings → Integrations. |
| `nova_not_configured` (`503`) | Expected fail-closed state when `ai.nova_endpoint` / `ai.nova_api_key` are unset. |
| `websites_*` / Nginx conflict guard | Deduplicate `server_name`, `default_server`, or `limit_req_zone` in `/etc/nginx/sites-enabled/` and `/etc/nginx/conf.d/`. |
| `legacy_php_bootstrap_removed` (`novus-installer`) | Selected Restore, Integrations/Security Entrance, or Cloudflare KMS on Step 16. Re-run with Fresh Install, `tier1_hybrid_auto_unseal`, and blank optional integrations. |

---

## 4. Emergency Recovery Playbooks

### Reset Locked-Out Initial Admin (`NID-0000000`)
```bash
sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
  /usr/local/bin/novus-id recover-panel-password NID-0000000
```
*(Requires local PostgreSQL Unix socket `/var/run/postgresql:5432`.)*

### Recover From SSO Redirect Loop (`enforce_panel_login`)
1. Open **`https://panel.domain.com/login?local=1`**.
2. Sign in locally with password/Passkey.
3. Open **Settings → SSO** (`SsoSettingsView.vue`), fix Issuer/Client ID/Secret, click **Probe**, or disable `enforce_panel_login`.
4. If `NOVUS_SSO_ONLY=true` was set in `/etc/novus/secrets/novus-panel.env`, set it to `false` and run `sudo systemctl restart novus-panel`.

### `master.sealed` Unseal Failure After VM Migration
`NOVUS_HYBRID_AUTO_UNSEAL_V1` binds `master.sealed` to `SHA-256(machine_id + primary_mac)`. Restore the original `/etc/machine-id` and primary MAC address, or re-seal from offline master key backup using `novus-panel rotate-master-key`.

### Check Nginx Conflicts Manually
```bash
grep -rnE "server_name|default_server|limit_req_zone" /etc/nginx/sites-enabled/ /etc/nginx/conf.d/
sudo nginx -t
```
