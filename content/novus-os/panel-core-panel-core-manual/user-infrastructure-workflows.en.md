---
id: user-infrastructure-workflows
cluster: novus-os
category: panel-core-panel-core-manual
order: 50
status: active
version: 0.12.1-dev
title: 'Infrastructure: Nodes, Docker & Websites'
description: Screen-by-screen guide covering Nodes (/nodes), OsLifecycleModal (all
  7 tabs), NodeNetworkQuotaModal, UpdateAgent, Dockers wizards and ServerManage.vue
  (all 10 tabs), live PTY console, Network Channels, Steam, and Websites (/network)
  with all 20 manage sub-tabs, 6 global sub-tabs, SSL, PHP-FPM, Supervisor, and Nginx
  conflict guard.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/infrastructure-workflows.md
managed_by: sync_private_docs
---
# Infrastructure: Nodes, Docker & Websites

Covers the **Infrastructure** sidebar group: **Nodes (`/nodes`)**, **Dockers (`/dockers/servers`, `/dockers/servers/:id`, `/dockers/services`)**, and **Websites / Network (`/network`)**.

---

## 1. Nodes & Agents (`/nodes`, `NodesIndex.vue`)

Nodes are Linux (`amd64` / `arm64`) hosts running **`novus-agent` (`v0.8.1-dev`)**. The primary host's local agent (`127.0.0.1:9443`) is pre-paired automatically by `novus-installer`.

### Adding or Installing a Remote Node

You can connect a remote node either by **manual pairing token** (recommended for strict least-privilege) or via the **Remote Installer Modal (`openRemoteModal`)**:

#### Option A — Manual Pairing Token (Recommended)
1. Install `novus-agent` on the remote host (see `agent-core/docs/DEPLOYMENT.md`).
2. On the remote host, run:
   ```bash
   sudo novus-agent generate-pairing-token --ttl-minutes 15
   ```
3. In **Infrastructure → Nodes → Add Node**, enter the hostname (`node2.domain.com`), gRPC port (`9443`), TLS server name, and the one-time `npair_<uuidv7>_<b64>` token (`POST /api/agents/register`).
4. Confirm status transitions to **`online`** (`agent_healthcheck_tick`).

#### Option B — Remote Installer Modal (`openRemoteModal` → `/api/agents/install/remote`)
| Field | Constraints / Notes |
| --- | --- |
| `host`, `host_alias` | Hostname/IP (e.g., `node2.domain.com`) and friendly label |
| `ssh_user`, `ssh_port` | Port range **`1..65535`** (default `22`) |
| `ssh_password` or `ssh_private_key` | Private key file picker accepts **`.pem`, `.key`, `.txt`** |
| `api_scheme`, `api_port`, `api_key` | Agent API port **`1..65535`** |

Also available: **`openAliasModal`** (rename display alias) and local agent install trigger (`/api/agents/install/local`).

### Node Network Quota Modal (`NodeNetworkQuotaModal.vue`)
Accessible from both **Nodes** and **Dashboard** (`novus:open-network-quota`):
- **`quota_value`** (`number`, `min=1`, `step=1`) — monthly traffic quota
- **`billing_cycle_day`** (`number`, `min=1`, `max=31`) — day of month billing resets
- **`wan_interface_override`** — optional explicit network interface (e.g., `eth0`, `ens3`)

### OS Lifecycle Modal (`OsLifecycleModal.vue`, 7 Tabs)
Opened via `novus:open-os-lifecycle` from any node card:

| Tab | Capabilities & Key Controls |
| --- | --- |
| **`updates`** | View pending OS updates; toggle `autoRebootAfterApply`; run major upgrade wizard (`wizardSnapshotName`) |
| **`packages`** | Search installed packages (`dpkgSearch`, `searchQuery`) |
| **`snapshots`** | Create (`snapshotFormName`, `snapshotFormDesc`), inspect, and roll back OS snapshots (`rollbackAutoReboot`) |
| **`policies`** | Configure `policyForm.maintenance_window_utc` and automated maintenance behavior |
| **`maintenance`** | Run diagnostic/repair tasks and host maintenance checks |
| **`ubuntu_pro`** | Attach/inspect Ubuntu Pro subscription (`proToken`) |
| **`licensing`** | View node licensing state (`NOVUS_LICENSE_ENFORCEMENT` defaults to `off`) |

### Checking Releases & Updating an Agent (`UpdateAgent`)
1. Open the target node and trigger **Check for Updates** (`/api/agents/action` — queries `SGC-NOVUS/agent` GitHub Releases).
2. Confirm compatibility (`panel-core` `0.12.1-dev` ↔ `agent-core` `v0.8.1-dev`).
3. Click **Update Agent**. `novus-agent` downloads the release binary and `checksums.txt`, verifies **SHA-256**, saves `/usr/local/bin/novus-agent.bak`, replaces `/usr/local/bin/novus-agent`, and restarts cleanly (**running containers are not interrupted**).

### Network Diagnostics & Cloud Remediation
- `/api/agents/network/diagnose` — runs live connectivity checks against the node.
- `/api/agents/network/cloud/remediate/plan` — **preview-only** remediation plan (see `agent-core/docs/NETWORK_GUEST_REMEDIATION_RUNBOOK.md` and `docs/manual/infrastructure/cloud_remediation_operator_compliance_runbook.md`).

---

## 2. Dockers: Servers & Services (`/dockers/servers`, `/dockers/services`)

Both routes share `ServicesIndex.vue` (`InstancesPanelRuntimeCoreFeatureModule.vue`), differentiated by the topbar scope chips (**Servers** for game workloads, **Services** for apps/web containers). Persistent data always resides under **`/var/lib/novus/volumes/{games,service,web}`** on the target node.

### Creating an Instance — Both Wizards & Exact Limits

#### Standard 3-Step Wizard (`InstancesCreateWizardWindow.vue`, steps `1..3`)
| Field | Validation / Slider Range |
| --- | --- |
| **`cpu_pct`** | **`10..800`** (% of 1 vCPU; `100` = 1 core) |
| **`ram_mb`** | **`64..65536`** (MiB) |
| **`disk_mb`** | **`0..102400`** (MiB; `0` = uncapped by panel) |
| **`swap_mb`** | **`0..32768`** (MiB) |
| **`id_segment_override`** | Optional custom segment for public nomenclature ID (`[A-Z0-9]{1,12}`) |
| **Ports** (`WizardNetworkCard.vue`) | Each port **`1..65535`**; previews allocation via `GET /api/network-channels/preview-allocation` |

#### Game Server 4-Step Wizard (`ServerCreateWizard.vue`, steps `1..4`)
Includes dynamic matrix variable validation (`validateVarField`), node selection (`WizardNodeCard.vue`), network channel allocation (`WizardNetworkCard.vue`), owner assignment (`WizardOwnersCard.vue`), and environment variables (`WizardVariablesCard.vue`).

### Managing an Existing Instance (`/dockers/servers/:id`, `ServerManage.vue` — 10 Tabs)

| Tab | What You Can Do | Key Endpoint(s) |
| --- | --- | --- |
| **`overview`** | Power controls (`start`, `stop`, `restart`, `kill`), CPU/RAM/network live charts, game runtime widget (`InstanceGameRuntimeWidget.vue`), players modal (`InstancePlayersModal.vue`), rename | `/api/instances/power`, `/stats`, `/stream`, `/api/client/servers/settings/rename` |
| **`console`** | **Live interactive PTY terminal (`InstanceConsole.vue`)** — mints a single-use ticket and connects via WebSocket! *(Use this tab, NOT standalone `/terminal`.)* | `POST /api/instances/{nid}/pty-ticket` → `GET /ws/instances/{nid}/pty?ticket=...` |
| **`parameters`** | Launch variables, env vars, image rebuild, Steam GSLT tokens (`SteamGsltManagerModal.vue`) & Workshop collections (`SteamWorkshopCreateModal.vue`, `SteamWorkshopSelectModal.vue`), map icon upload | `/api/instances/profile*`, `/api/steam/gslt/*`, `/api/steam/workshop/collections`, `/api/instances/map-icon/upload` |
| **`files`** | Scoped instance file browser (`InstanceFiles.vue`) and file gateway permission fixes | `/api/container-fs/{list,read,write,mkdir,delete}`, `/api/file-gateways/*` |
| **`databases`** | Per-instance databases (`InstanceDatabases.vue`): list, create, delete, reset password | `/api/instances/databases*` |
| **`network`** | Assigned channel pool (`InstanceNetworkManager.vue`, `InstanceNetworkTab.vue`), port edits (`_edit_port`), `user_id` (`min=1`), open/close ports, swap primary/reserve | `/api/network-channels/*`, `/api/sites/ports/{open,close}` |
| **`backups`** | Instance snapshots (`InstanceBackups.vue`): list, create, lock/unlock, restore, delete | `/api/backups/instance`, `/instance/restore`, `/delete` |
| **`schedule`** | Automated cron power/action schedules (`InstanceSchedules.vue`, evaluated by `instance_schedule_worker`) | `/api/instances/schedules*` |
| **`access`** | Delegated subusers (`InstanceUsers.vue`): grant/revoke per-instance rights | `/api/instances/subusers/{grant,revoke}` |
| **`settings`** | Resource limits, dependencies, preserving reinstall, cross-node transfer, adopt orphan volumes, delete (`InstanceDeleteModal.vue`) | `/api/instances/update`, `/provision`, `/reinstall`, `/transfers/initiate`, `/delete` |

### Preserving Reinstall vs Cross-Node Transfer
- **Preserving Reinstall (`NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED=true` default):** Rebuilds container runtime while preserving persistent user volumes via durable receipts (`reinstall_worker`). If stuck in **`reconciling`**, inspect `journalctl -u novus-panel` and `<dirname(state)>/reinstall-receipts`.
- **Cross-Node Transfer:** Initiated via `/api/instances/transfers/initiate`. **Important:** All **8** `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` flags on `novus-agent` and `NOVUS_INSTANCE_TRANSFER_*_ENABLED` flags on `novus-panel` default to **`false`** — enable them explicitly on both Panel and participating nodes first.

### Network Channel Pool (`/api/network-channels/*`)
Reusable per-node endpoint pool (`ip`, `host_port`, `protocol`, `role`: `primary` \| `reserve` \| `client` \| `sourcetv`, `bind_scope`: `all` \| `game` \| `service` \| `web` \| `matrix`). Supports single create, batch range create, assign, unbind, swap primary/reserve, and allocation preview (`preview-allocation`).

> **Orphan containers & unbound volumes:** Use `/api/instances/adopt` to bring pre-existing Docker containers into `panel_instances`, and `/api/instances/unbound-volumes` to inspect leftover volume directories before deleting.

---

## 3. Websites, Nginx, PHP-FPM & SSL (`/network`, `WebsitesIndex.vue`)

Manages both **containerized web apps** (`/var/lib/novus/volumes/web`, symlinked at `/www/containers`) and **classic host-level sites** (`/www/sites`).

### 4 Primary Tabs
| Tab | Component | Responsibilities |
| --- | --- | --- |
| **`sites`** | `WebsitesSitesTab.vue` | Site list, health status, quick toggles, create (`websites-create-site`), clone (`websites-clone-site`), adopt, logs (`websites-site-logs`), raw config editor (`websites-config-editor`), global settings (`websites-global-settings`) |
| **`dns`** | `WebsitesDnsTab.vue` | Cloudflare DNS integration (`dns.domain`, `dns.filterType`, `dns.cfTokenInput` password, `dns.form.{domain,type,content,proxied}` — `/api/sites/dns/*`) |
| **`ssl`** | `WebsitesSslTab.vue` | Certificate inventory, details modal (`websites-cert-details`), Let's Encrypt HTTP-01 / Cloudflare DNS-01 / custom PEM issuance, `hstsEnabled`, **`renewDaysBefore`** (`14..30`), `tls_protocols` (`TLSv1.2`/`TLSv1.3`), `http2` |
| **`php`** | `WebsitesPhpTab.vue` | PHP-FPM versions, pool controls (`reload`, `restart`), PHP INI editor (`websites-php-ini`) |

### Manage Site Modal (`websites-manage-site`) — All 20 Sub-Tabs
`summary` · `domains` (aliases) · `directories` (autoindex `enabled`/`exact_size`/`localtime`, default index) · `routing` · `rewrites` (presets & custom) · `redirects` (301/302 save/toggle/delete) · `proxy` (reverse proxy routes & cache purge) · `ssl` (cert binding & TLS suite) · `chain` (certificate chain) · `access` (Basic Auth, hotlink protection, execute-deny, traffic limits) · `backups` (site backup create/restore/download/delete) · `logs` (view/clear) · `raw` (direct Nginx vhost config + revisions/rollback/revert) · `php` · `pool` · `modules` · `runtime` (Supervisor Python/background apps: `create-venv`, `env`, `install-deps`, `start`) · `core` (`maintenance`, `enabled`, `openBasedir`, `protectHidden`) · `error` (custom error pages) · `danger` (reset-default / delete).

### Global Websites Settings Modal (`websites-global-settings`) — 6 Sub-Tabs
`default_site` · `welcome_page` · `cdn_realip` · `php_cli` · `global_security` · `global_ssl`.

### Nginx Conflict Guard (`agent-core` `v0.8.1-dev+`)
Before applying or reloading any configuration (`nginx/test`, `nginx/reload`), `novus-agent`'s `conflicts.go` rejects:
- Duplicate **`server_name`** on the same listen socket
- Duplicate **`default_server`** on the same socket
- Colliding **`limit_req_zone`** names

If a save is rejected, deduplicate `/etc/nginx/sites-enabled/` and `/etc/nginx/conf.d/` and retry.

> **ACME auto-renewal:** Certificates renew automatically every **12 hours** via `agent-core/pkg/acme` when `ssl/auto-renew` is enabled.
