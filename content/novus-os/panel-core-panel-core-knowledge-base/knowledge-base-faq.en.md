---
id: knowledge-base-faq
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 30
status: active
version: 0.12.1-dev
title: Frequently Asked Questions (FAQ)
description: Deep role-organized FAQ covering architecture, installation, NOVUS-ID
  OIDC, roles, Terminal/PTY, Docker/game servers, Websites/SSL, Databases, Files/VFS,
  Backups, Modules, and DR.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/faq.md
managed_by: sync_private_docs
---
# Frequently Asked Questions (FAQ)

## General & Architecture

**Does NOVUS-OS require PHP or Node.js at runtime?**  
No. Since `f68b3b8`, `panel-core` runs as two Go binaries (`novus-panel` and `novus-id`) with embedded Vue 3.5 SPAs. Node.js 26 is strictly build-time only. PHP files remaining inside `SGC-NOVUS/modules/modules/*/src/Backend/` are legacy reference artifacts.

**Why are `panel-core`, `agent-core`, and `installer` separate repositories?**  
Least-privilege blast-radius isolation: `panel-core` owns auth/policy/DB/UI ("brain"), `agent-core` owns privileged host execution ("hands and feet"), and `installer` is an ephemeral bootstrapper that exits and removes itself once done.

**Can I override the `novus-id` root `/` redirect?**  
Yes — set `NOVUS_ID_PUBLIC_SITE` in `/etc/novus/secrets/novus-id.env` to your public portal URL.

## Installation (`novus-installer`)

**Why did the installer assign `global_admin` instead of `system_admin` to `NID-0000000`?**  
`system_admin` requires a pre-enrolled WebAuthn Passkey (`identity_mfa_unavailable`). Using `global_admin` lets you sign in with your bootstrap password, enroll TOTP + Passkeys, and then elevate or delegate securely.

**Why did Step 16 fail with `legacy_php_bootstrap_removed`?**  
In `v0.2.4-dev`, Restore mode, Security Entrance / Integrations during bootstrap, and Cloudflare KMS still call a removed PHP helper. Choose **Fresh Install**, **`tier1_hybrid_auto_unseal`**, and leave optional integrations blank; configure them inside `novus-panel` after startup.

**How do I save my bootstrap password?**  
Click **Download TXT** during install or on the **Success** screen to save `novus-credentials.txt`. If lost, run `novus-id recover-panel-password NID-0000000` on the host over `/var/run/postgresql:5432`.

**Does `novus-installer` support unattended CLI installs or `--uninstall`?**  
No — only `--listen`, `--dev`, `--dry-run`, and `--version`. For manual teardown, follow `installer/docs/ROLLBACK.md`.

## Accounts, OIDC & Roles

**Is there a `reseller`, `manager`, `support`, or `client` system role?**  
No. The 7 seeded roles in `0014` are `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, and `system_admin`. Use `server_admin`, `db_manager` *(after granting permissions explicitly!)*, or per-instance subusers (`/dockers/servers/:id` → **Access**).

**Why can't a newly assigned `db_manager` user manage databases right away?**  
In `0014_novus_id_iam_vfs_baseline_pg18.sql` and `0042`, `db_manager` inherits `viewer` and starts with **zero direct `role_permissions` grants**. Assign `platform.database.manage`, `platform.database.backup.export`, and/or `platform.database.backup.restore` explicitly via **System → Users → IAM**.

**How long do `novus-id` OIDC codes and tokens live?**  
Authorization code: **`2 minutes`**. Access token: **`5 minutes`**. Refresh token: **`24 hours`**. Signed with `RS256` + `PKCE S256`.

**How many self-service OAuth2 apps can a regular user create (`0082`)?**  
Up to **`10`** owned apps (`nid_app_...` / `nsec_...`, bcrypt cost 10, max **8 HTTPS-only** redirect URIs, no userinfo/`#fragment`, fixed `confidential`, `is_trusted=false`).

**How many recovery codes are generated for TOTP?**  
**10** one-time codes formatted `XXXX-XXXX` (alphabet `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`).

**Why does `GET https://id.domain.com/health` return `404`?**  
Intentional Nginx security control. Query `http://127.0.0.1:18086/health` locally over SSH instead.

**I locked myself out with `enforce_panel_login` — how do I recover?**  
Visit **`https://panel.domain.com/login?local=1`**. If `NOVUS_SSO_ONLY=true` is set in `/etc/novus/secrets/novus-panel.env`, set it to `false` and restart `novus-panel`.

**What does HTTP `423 step_up_required` mean?**  
The action requires a fresh 6-digit TOTP verification. Complete the modal (`POST /api/auth/mfa/verify`) and retry.

## Terminal, Servers, Websites, Databases & Files

**Why does standalone `/terminal` say `pty_instance_required`?**  
In `0.12.1-dev`, `/terminal` (`TerminalIndex.vue`) acts as a log-viewer sidebar only (`buildSocketUrl()` returns `null`). To open a live interactive PTY shell, go to **Infrastructure → Dockers → Servers → `<server>` → Console** (`InstanceConsole.vue`).

**Can I open an SSH shell on port `2022`?**  
No. `novus-agent`'s `:2022` listener is **SFTP-only** — shell and `exec` handlers are intentionally disabled.

**Why did cross-node instance transfer fail to start?**  
All 8 `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` flags on `novus-agent` and `NOVUS_INSTANCE_TRANSFER_*_ENABLED` flags on `novus-panel` default to **`false`**. Enable them explicitly on both sides first.

**Do I need MariaDB installed to run `panel-core`?**  
No. Control-plane data runs strictly on **PostgreSQL 18** (`novus_os`, `novus_id`, `novus_sd`). `PAYLOAD_DB_*` (MariaDB) is optional for hosted customer databases.

**Why do two migration files share prefix `0024_`?**  
Historically `0024_novus_os_vfs_upload_sessions_pg18.sql` and `0024_panel_backup_artifacts_pg18.sql` share the prefix. Both are idempotent and applied cleanly by `deploy/migrate-postgres.sh`.

**Why did Nginx reject my website config change in `v0.8.1-dev`?**  
The new conflict guard (`conflicts.go`) blocks duplicate `server_name`, duplicate `default_server`, and colliding `limit_req_zone` names across `/etc/nginx/sites-enabled/` and `/etc/nginx/conf.d/`.

**What are the archive and upload caps in Files (`/files`)?**  
Default Nginx proxy upload: `64 MiB`. Chunked upload: `4 MiB` chunks up to `10 GiB` (2h TTL). Direct agent streaming upload: bypasses Nginx when all 4 `NOVUS_AGENT_UPLOAD_*` vars are set. Archive extract/compress: `512 MiB` archive, `10,000` entries, `1 GiB` single file, `4 GiB` total extracted bytes.

**Why are `Bots`, `Loader Studio`, and `Matrices Editor` missing from the sidebar?**  
They are deferred v1.1 modules stripped from `core-go/web/dist` (`__NOVUS_INCLUDE_V11_MODULES__ = false`) and blocked by `audit-go-openapi -strict`. *(Note: agent gRPC intent `matrix.deploy` still works.)*

**Why does `POST /api/v1/ai/nova/chat` return `503 nova_not_configured`?**  
Fail-closed default when `ai.nova_endpoint` and `ai.nova_api_key` are unset in Settings → Integrations.

## Backups, Modules, Upgrades & Security

**How do I adjust `novus-agent` CPU/RAM limits?**  
Change `NOVUS_AGENT_RESOURCE_PROFILE` (`tiny`, `standard`, `performance`) in `/etc/novus/novus-agent.env` (consumed by systemd drop-in `20-resource-profile.conf`, not the Go binary) and run `sudo systemctl daemon-reload && sudo systemctl restart novus-agent`.

**How do I upgrade `novus-agent` safely?**  
Open **Infrastructure → Nodes → Check for Updates → Update Agent** (`UpdateAgent` verifies SHA-256 against `checksums.txt`, keeps `/usr/local/bin/novus-agent.bak`, and restarts cleanly without stopping containers).

**Why does `modules/registry/index.json` show `1.0.0` for every module?**  
`registry/index.json` is from `2026-11-07` and has not been rebuilt/re-signed after module bumps (`1.1.0`, `1.1.1`, `1.2.0`). See each module's `docs/technical-spec.md` for verified disk vs registry parity.

**Why is `service-desk` listed as a stub if `/service-desk` works in the Panel?**  
The separate `modules/modules/service-desk` plugin is empty (0 UI files, 0 routes). The working Panel `/service-desk` route is served directly by `panel-core`'s built-in Go **`ims`** domain.

**Is Ed25519 license enforcement turned on by default?**  
No. `NOVUS_LICENSE_ENFORCEMENT` defaults to `off` in both `panel-core` and `agent-core`.
