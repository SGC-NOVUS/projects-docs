---
id: user-administration
cluster: novus-os
category: panel-core-panel-core-manual
order: 70
status: active
version: 0.12.1-dev
title: System & Administration Guide
description: Complete administrator manual for Users & IAM (/users), Scheduler & Script
  Hub (/scheduler), Settings 9 tabs incl. Nomenclature and SSO/External OIDC (/settings),
  Security Hub UFW/Fail2Ban/SSH (/security), and standalone /terminal behavior.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/administration.md
managed_by: sync_private_docs
---
# System & Administration Guide

Covers the **System** and **Administration** sidebar groups: **Users & IAM (`/users`)**, **Scheduler (`/scheduler`)**, **Settings (`/settings`)**, **Security (`/security`)**, and **Terminal (`/terminal`)**.

---

## 1. Users & IAM (`/users`, `UsersPanelFeatureModule.vue`)

Requires `access.identity.read` / `access.identity.manage` / `access.user.manage` (and `iam.role.manage` for roles/policy groups).

### Sections
1. **User Directory:** Create (`users-create-modal`, `email` validated as `type="email"`), invite, update, delete, assign role (`users-role-modal`), toggle active/suspended, reset MFA/TOTP, inspect/revoke sessions (`revoke`, `revoke-all`), impersonate (audited), and inspect detail drawer (`users-detail-drawer`).
2. **Access Order Review Queue:** Filter by `all` / `pending` / `provisioned` / `denied`; approve or deny requests submitted from `/profile` (`users-review-decision`).
3. **IAM Roles & Permissions Matrix (`users-role-editor`):** Create/edit custom roles and toggle permissions. **All 7 seeded system roles are read-only** (`iam_system_role_protected`). Remember `db_manager` starts with zero direct database grants in `0014`/`0042` — grant explicitly if needed.
4. **Dynamic OIM Policy Groups (`users-policy-group-editor`):** Priority **`0..9999`**, toggle role/policy bindings, conditional IP allowlists, and step-up MFA rules.
5. **VFS Access Rules:** Restrict filesystem paths by `subject_type` (`user`\|`role`), `subject_id`, `agent_id` (UUID or `*`), `path_prefix`, `mode` (`ro`\|`rw`), and `label` (`/api/iam/vfs-rules*`).

### Backing Endpoints
- `/api/users` (+ `/create`, `/update`, `/delete`, `/invite`, `/role`, `/set-role`, `/toggle`, `/reset-mfa`, `/sessions`, `/session/revoke`, `/sessions/revoke`, `/sessions/revoke-all`, `/impersonate`, `/orders/create`, `/orders/{mode}`)
- `/api/iam/{overview,roles,permissions,role/*,policy-groups,policy-group/*,vfs-rules,vfs-rules/create,vfs-rules/delete}`

---

## 2. Scheduler & Script Hub (`/scheduler`, `SchedulerIndex.vue`)

Evaluated continuously by **`automatic_scheduler`** (`novus-panel`) and dispatched via `novus-agent`'s `panel_command_worker` (`scheduler.task.execute`). License-checked via `VerifyLicense` when `NOVUS_LICENSE_ENFORCEMENT=on`.

### Tabs & Modals
- **Tabs:** `system` · `user`.
- **`scheduler-task-modal`:** `task_type`, `name`, `node_agent_id`, `action`, `target`, `args_text`, `script_ref`, `script_source`, `url`, `method`, `headers_json`, `body`, `preflight_json`, `cloud_sync`, `is_active`, **`timeout_sec`** (`1..120`).
  - **Schedule fields & ranges:** `mode`, `time` (`type="time"`), `anchor_date` (`type="date"`), `at` (`type="datetime-local"`), **`minute`** (`0..59`), **`day`** (`1..31`), `weekday`, **`interval`** (`1..365` days / `1..1440` min / `1..3600` sec depending on mode).
- **`scheduler-script-hub` & `scheduler-script-preview`:** Create, read, edit, preview, and delete reusable scripts (`slug`, `name`, `description`, `content`).

### Backing Endpoints
`/api/scheduler/{list,types,add,update,remove,run,run-due,history,preview,script-hub,script/read,script/save,script/delete}`.

> **Common error:** `scheduler_agent_contract_missing` — verify `NOVUS_AGENT_PANEL_URL` and shared secret/token are configured on the target `novus-agent`.

---

## 3. Settings (`/settings`, `SettingsPanelFeatureModule.vue`)

### Active Tabs & Key Modals
Primary tabs shown in Settings: **`core`**, **`appearance`**, **`nomenclature`**, **`integrations`**, **`notifications`**, **`security`**, **`sso`** *(plus `users` and `nodes` embedded tabs when routed; `SettingsResourcePoolsTab.vue` exists on disk but is filtered out of `primaryTabs` alongside `users`/`nodes`)*.

Global overlays:
- **`settings-kv-editor`** — raw category/key/value editor (checkbox, number `1..65535`, URL, password, description)
- **Integration Hub Editor** — dynamic provider form (`smtp_port` `1..65535`, encrypted password fields, read-only canonical OAuth redirect URI for `discord`, `google`, `github`, `steam`, `telegram`, `microsoft`)
- **`settings-delete-modal`** — requires typing the **exact key name** before Delete unlocks
- **Encrypted JSON Export / Import** — `.json` file + passphrase confirmation + Step-Up TOTP check

### Exact Tab-by-Tab Configuration & Validation Bounds

| Tab | Key Settings & Exact Client Validation Ranges |
| --- | --- |
| **`core`** (`SettingsCoreTab.vue`) | **`panel_port`** (`1..65535`), **`session_timeout`** (`5..10080` min), **`agent_request_timeout`** (`3..120` s), **`agent_connection_timeout`** (`1..60` s), **`prune_logs_age`** (`1..365` days), public docs URL fallback (`https://docs.domain.com`) |
| **`appearance`** (`SettingsAppearanceTab.vue`) | Panel name, browser tab title template, logo upload (**`3 MiB`** Nginx cap on `/api/branding/upload`), clear logo, Light/Dark + 4 theme options *(CSS aliases both `neon_blue`/`neon-blue` and `midnight`/`nebula`)* |
| **`nomenclature`** (`SettingsNomenclatureTab.vue`) | Dual-layer IDs: immutable internal **UUIDv7** + monotonic public prefixes (`NID-`, `NOD-`, `NGP-`, `SVC-`, `WEB-`, `GRP-`, `SES-`, `TRX-`, `TCK-`, `MSG-`, `AUD-`, `MTX-`, `DOC-`). Shared vs individual counter mode! **`edit_name`** (`required`, `maxlength=191`), **`edit_prefix`** (`maxlength=32`), **`edit_description`** (`maxlength=255`), **`edit_format_pattern`** (`maxlength=191`), **`edit_pad_length`** (`1..20`), **`edit_min_step`/`edit_max_step`** (`1..1000000`, `max >= min`), **`edit_current_value`** (`>= minimum_individual_next` — decreasing returns **`409 counter_value_would_repeat_id`**!). Note: `novus-installer` reserves `NID-0000000`. |
| **`integrations`** (`SettingsIntegrationsTab.vue`) | Cloudflare DNS, SMTP, Telegram, Steam, OAuth providers, optional AI (`ai.nova_endpoint` / `ai.nova_api_key`), health check (`/api/integrations/health`), module registry sync (`/api/integrations/modules/registry/{status,sync}`), master key ack |
| **`notifications`** (`SettingsNotificationsTab.vue`) | Outbound delivery channels & test alerts (Email, Telegram `/api/ims/telegram/test`, webhooks) |
| **`nodes`** (`SettingsNodesTab.vue`) | **`games_pct`** (`0..100`, step `5`), `cpu_max` / `ram_max` / `disk_max` (`min=0`) |
| **`users`** (`SettingsUsersTab.vue`) | Default overrides (e.g., GSLT override `maxlength=191`) |
| **`security`** (`SettingsSecurityTab.vue`) | Security Entrance **`port`** (`1..65535`), **`window_seconds`** (`30..86400`), **`max_attempts`** (`1..1000`), **`block_seconds`** (`60..604800`), Master Key health/init/recovery key, Cloudflare KMS deploy, DB migration preview/run |
| **`sso`** (`SettingsSsoTab.vue` → `SsoSettingsView.vue`) | Split **Own IdP (`novus-id`)** vs **External OIDC (`sso_external`, hot-reloaded)**. Sub-tabs: **`clients`**, **`providers`**, **`mail`**. Modals: **`ClientEditorModal.vue`** (`general`/`routing`, logo upload `png`/`jpeg`/`webp`/`svg+xml`/`x-icon`), **`ProvidersConfigModal.vue`**, **`MailGatewayTab.vue`**. Includes **One-Click NOVUS•ID TLS/Nginx Provisioning** (`2674232`), external issuer probe (`/api/novusid/admin/external/probe`), audit session revoke, and **`enforce_panel_login`** toggle (`a8d7e8e` — always keep `?local=1` break-glass URL handy!). |

---

## 4. Security (`/security`, `SecurityIndex.vue`)

Requires `security.hub.{view,rotate}`, `security.firewall.manage`, or `security.ssh.manage`.

| Tab | Controls & Modals | Backing APIs |
| --- | --- | --- |
| **`firewall`** | Enable/disable UFW, list rules, add/remove rule (`security-rule-modal`: `target`, `comment`; destructive confirm via `security-confirm-modal`) | `/api/security/firewall/{status,add,remove,enable,disable}` |
| **`fail2ban`** | List jails, inspect banned IPs, unban address | `/api/security/fail2ban/{jails,status,unban}` |
| **`ssh`** | Read-only inspection of node SSH configuration | `/api/security/ssh/config` |

---

## 5. Standalone Terminal Screen (`/terminal`, `TerminalIndex.vue`)

> **Important behavioral note (`0.12.1-dev`):** The standalone `/terminal` screen currently provides a **log viewer sidebar** (`GET /api/terminal/files`), **not** a live interactive shell. Its internal `buildSocketUrl()` returns `null` and sets `lastError = 'pty_instance_required'` on connect.
>
> **How to open a live interactive PTY shell:** Open **Infrastructure → Dockers → Servers → `<instance>` → Console tab** (`/dockers/servers/:id`), powered by `InstanceConsole.vue` (`POST /api/instances/{nid}/pty-ticket` → `GET /ws/instances/{nid}/pty?ticket=...`).
>
> Also note: `terminal` is mapped in `allowedPanelModules` (`platform.terminal.access`, `instance.console`), and `novus-agent`'s SSH port `:2022` is **SFTP-only**.
