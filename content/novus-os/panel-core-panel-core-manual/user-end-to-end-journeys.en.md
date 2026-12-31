---
id: user-end-to-end-journeys
cluster: novus-os
category: panel-core-panel-core-manual
order: 80
status: active
version: 0.12.1-dev
title: End-to-End User Journeys
description: Four complete verified walkthroughs from fresh VPS to HTTPS website,
  Docker/game server with Restore Drill, multi-node corporate SSO, and incident recovery
  + key rotation.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/end-to-end-journeys.md
managed_by: sync_private_docs
---
# End-to-End User Journeys

Follow these complete scenarios from start to finish to see how `installer`, `panel-core`, `novus-id`, `agent-core`, and `modules` fit together in real workflows.

---

## Journey A — Fresh VPS to Production HTTPS Website

1. **Prepare DNS:** Create `A` records for `panel.domain.com`, `id.domain.com`, and `site.domain.com` pointing to your VPS IP.
2. **Run `novus-installer` (`v0.2.4-dev`):**
   - Download the binary and verify `checksums.txt`.
   - Start over an SSH tunnel: `sudo ./novus-installer --listen 127.0.0.1:8080`.
   - Complete the 7 wizard steps using **Fresh Install**, **Let's Encrypt** *(remember `v0.2.4-dev` SAN includes `id.<domain>`)*, **Local PostgreSQL**, **`tier1_hybrid_auto_unseal`**, and **blank optional integrations** *(Step 16 Restore / Integrations / Cloudflare KMS return `legacy_php_bootstrap_removed`)*.
   - Click **Download TXT** (available during setup and on the **Success** screen) to save **`novus-credentials.txt`** before the installer deletes itself.
3. **Secure `NID-0000000` (`global_admin`):**
   - Sign in at `https://panel.domain.com/login` with `NID-0000000` and the bootstrap password.
   - Open **Profile → Security** (`GoPasskeys.vue` / TOTP): enroll TOTP, save your **10 recovery codes (`XXXX-XXXX`)** offline, and register at least **two WebAuthn Passkeys**.
4. **Confirm local node health:** Open **Infrastructure → Nodes** and confirm `127.0.0.1:9443` reports **`online`**.
5. **Create the website:**
   - Open **Infrastructure → Websites → Add Website** (`websites-create-site`).
   - Enter `site.domain.com`, select PHP/static/proxy/container target, and choose one of the **24 Nginx presets**.
   - Open the **SSL** tab and issue **Let's Encrypt HTTP-01** (ensure port `80/tcp` is open) or **Cloudflare DNS-01**. Set `renewDaysBefore` (`14..30`).
   - Save. `agent-core` `v0.8.1-dev`'s **conflict guard** verifies no duplicate `server_name`, `default_server`, or `limit_req_zone` exists.
6. **Upload content:** Open **Resources → Files**, navigate into `/var/lib/novus/volumes/web/...`, and upload/extract your files (respecting `512 MiB` / `10,000` entry limits, chunked upload `4 MiB` up to `10 GiB`, or SFTP `:2022`).
7. **Monitor uptime:** Open **Overview → Monitoring → Add Target** (`monitoring-new-target`), create an **`http`** probe for `https://site.domain.com` (`interval_sec: 60`, `timeout_ms: 5000`, `expect_status: 200`), and trigger **Probe Now**.

---

## Journey B — Game / Docker Server with Backups & Automated Restore Drill

1. **Create the instance:** Open **Infrastructure → Dockers → Servers → Create Instance** (`ServerCreateWizard.vue`, 4 steps). Pick node, matrix/image, `cpu_pct` (`10..800`), `ram_mb` (`64..65536`), `disk_mb` (`0..102400`), `swap_mb` (`0..32768`), and port (`1..65535`).
2. **Add game settings:** On `/dockers/servers/:id` → **Parameters**, enter Steam GSLT token and Workshop collection IDs.
3. **Start & attach to live console:** On **Overview**, click **Start**. Switch to the **Console tab (`InstanceConsole.vue`)** — this mints a ticket via `POST /api/instances/{nid}/pty-ticket` and opens `GET /ws/instances/{nid}/pty?ticket=...`. *(Do not use standalone `/terminal` for live PTY.)*
4. **Automate restarts:** On **Schedule**, create an off-peak restart job evaluated by `instance_schedule_worker`.
5. **Delegate safely:** Create an account in **System → Users** with `server_admin` (or grant per-instance access under **Access** tab `/api/instances/subusers/grant`) so the operator manages only this server.
6. **Configure Zero-Knowledge Backup + Restore Drill:**
   - Open **Resources → Backups → Storages**, run `backups-storage-wizard` (optionally enable Rclone Crypt AES-256-GCM and save the recovery key offline via `backups-recovery-key-modal`).
   - Under **Plans** (`backups-plan-modal`), schedule daily backups (`retention_days` `1..3650`).
   - Run an initial backup and **Lock** it as a golden baseline.
   - Open **`GoRestoreDrill.vue`** (`<details data-panel-operations>`), enter `artifact_id`, a new UUID `operation_id`, and your 6-digit TOTP code (`backup_copy_totp`), and confirm the drill completes green.

---

## Journey C — Multi-Node Cluster & Corporate External OIDC SSO

1. **Provision Node 2:** Install `novus-agent` (`v0.8.1-dev`) via `dist/install-novus-agent.sh` (SHA-256 verified), enable mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`), confirm `Type=notify` / `WatchdogSec=30` active, and verify NTP sync (`±15s`).
2. **Pair Node 2:** Run `sudo novus-agent generate-pairing-token --ttl-minutes 15`, then add `node2.domain.com:9443` under **Infrastructure → Nodes**.
3. **Confirm update path:** Click **Check for Updates** on Node 2 to verify GitHub release connectivity (`SGC-NOVUS/agent`).
4. **Configure External OIDC (`sso_external`, hot-reloaded):**
   - Open **Administration → Settings → SSO** (`SsoSettingsView.vue`).
   - Enter Issuer URL (`https://sso.domain.com`), Client ID, and Client Secret; confirm redirect URI `https://panel.domain.com/api/auth/sso/callback`.
   - Click **Probe** (`/api/novusid/admin/external/probe`) to validate discovery metadata.
5. **Test before enforcing:** Open an incognito window and complete SSO login end-to-end.
6. **Enforce & document break-glass:** Toggle **`enforce_panel_login`** (`a8d7e8e`). Confirm unauthenticated requests redirect to SSO, and record the emergency bypass URL **`https://panel.domain.com/login?local=1`** in your operations runbook.
7. **Optional — issue developer OAuth2 apps:** Developers can sign in at `https://id.domain.com/account` → **OAuth Apps** and self-register up to **10** apps (`nid_app_...` / `nsec_...`, PKCE `S256`, HTTPS-only redirects, `is_trusted=false`).

---

## Journey D — Incident Response, Recovery & Secret Rotation

1. **Detect & triage:** Review active alerts in **Overview → Monitoring** and **IMS (`/service-desk`)**. Run:
   ```bash
   sudo systemctl status novus-panel novus-id novus-agent nginx postgresql --no-pager
   sudo journalctl -u novus-panel -u novus-id -u novus-agent -n 120 --no-pager
   ```
   Use `novus-grpc-probe` if a node reports `agent_contract_unavailable`.
2. **Lookup exact error code:** Match the returned JSON error code against [Troubleshooting & Error Code Registry](../TROUBLESHOOTING.md) (e.g., `423 step_up_required`, `sso_unavailable`, `database_restore_transfer_failed`, `oauth_app_limit_reached`, `503 nova_not_configured`, `reconciling`).
3. **Restore affected workload/data:** Restore from the latest Restore-Drill-verified snapshot, or execute a full PostgreSQL recovery from `.dump` files using [Databases & DR Runbook](../operators/databases-and-dr.md).
4. **Rotate exposed credentials:** Following [Key, Certificate & JWKS Rotation](../operators/key-and-cert-rotation.md), rotate compromised API keys, OAuth2 client secrets (`client-rotate` or Account Portal), agent HMAC secret (`RotateMasterSecret`), `novus-id` RSA signing key (`active.pem` + `NOVUS_ID_RETIRED_JWKS_FILE`), or `master.sealed` (`novus-panel rotate-master-key`).
5. **Post-incident verification:** Revoke sessions across compromised accounts, confirm `novus-panel audit-node-credentials` exits `0`, test `https://panel.domain.com/login?local=1` and SSO discovery, and record root cause in **IMS (`/service-desk`)**.
