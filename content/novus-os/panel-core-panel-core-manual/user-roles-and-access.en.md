---
id: user-roles-and-access
cluster: novus-os
category: panel-core-panel-core-manual
order: 30
status: active
version: 0.12.1-dev
title: Roles, Permissions & Access Control
description: Exact catalog of all 7 seeded system roles, inheritance graph, all 53
  seeded PostgreSQL permissions (0014, 0029, 0042), db_manager direct-grant note,
  allowedPanelModules mapping, OIM policy groups, VFS rules, and HTTP 423 step-up
  MFA.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/roles-and-access.md
managed_by: sync_private_docs
---
# Roles, Permissions & Access Control

NOVUS-OS enforces authorization strictly on the Go backend (`identityRouteBoundary`, `iam`, OIM policy groups, and `vfs_access_rules`). Hiding buttons in Vue is strictly UX convenience — every API request is independently authorized.

> **No legacy hosting roles:** NOVUS-OS seeds exactly **7 system roles** (`0003_novus_id_runtime_pg18.sql` and `0014_novus_id_iam_vfs_baseline_pg18.sql`). There are **no** built-in `reseller`, `manager`, `support`, or `client` system roles. End users without panel rights use `https://id.domain.com/account` or instance-scoped subuser grants.

---

## 1. Seeded System Roles & Inheritance Graph

All 7 roles are seeded with `is_system = TRUE` and `is_template = FALSE` (protected from deletion/edit in the IAM UI):

```mermaid
flowchart BT
  V["viewer (global)"] --> O["operator (global)"]
  O --> A["admin (global)"]
  A --> GA["global_admin (global)"]
  GA --> SA["system_admin (global · Passkey mandatory)"]
  O --> SrvA["server_admin (scoped: server)"]
  V --> DBM["db_manager (scoped: database)"]
```

| Role | Scope | Direct + Transitive Inheritance (`0014`) | Direct Grant Summary |
| --- | --- | --- | --- |
| **`viewer`** | `global` | — | Read-only baseline (`access.dashboard.view`, `platform.dashboard.view`, `platform.instances.read`, `platform.agents.read`, `platform.vfs.read`, `platform.monitoring.read`, `platform.matrix.read`, `platform.bots.read`, `platform.backup.read`, `access.identity.read`) |
| **`operator`** | `global` | `viewer` (1) | Daily runtime ops (`infra.container.*`, `platform.instances.write`, `platform.vfs.write`, `platform.site.manage`, `platform.backup.create`, `platform.incident.manage`, `platform.database.manage`, `instance.*` except `instance.admin`, deferred `matrix.sync`/`loader.*`/`bots.manage`) |
| **`server_admin`** | `server` | `operator` (1), `viewer` (2) | Server-scoped runtime & instance management (`platform.instances.{read,write}`, `platform.vfs.{read,write}`, `platform.site.manage`, `platform.backup.read`, `platform.bots.{read,manage}`, `instance.*` except `instance.admin`) |
| **`db_manager`** | `database` | `viewer` (1) | **Receives ZERO direct `role_permissions` grants in `0014` or `0042`!** An administrator must explicitly grant `platform.database.manage`, `platform.database.backup.export`, and/or `platform.database.backup.restore` before assigning this role for DBA work. |
| **`admin`** | `global` | `operator` (1), `viewer` (2) | Broad administration incl. `platform.instances.admin`, `platform.vfs.root` *(critical)*, `platform.settings.manage`, `platform.api_token.reveal` *(critical)*, `platform.backup.restore`, `access.user.manage`, `access.identity.{read,manage}`, `iam.role.manage`, `security.*`, `platform.database.backup.{export,restore}` *(critical)* |
| **`global_admin`** | `global` | `admin` (1), `operator` (2), `viewer` (3) | Assigned to **`NID-0000000`** by `novus-installer` `v0.2.4-dev+` so bootstrap password login works without a pre-enrolled Passkey |
| **`system_admin`** | `global` | `global_admin` (1), `admin` (2), `operator` (3), `viewer` (4) | Top owner role — **strictly requires a pre-enrolled WebAuthn Passkey** (`identity_mfa_unavailable` otherwise) |

---

## 2. Complete Catalog of All 53 Seeded Permissions

Exact ground truth from `0014_novus_id_iam_vfs_baseline_pg18.sql` (**50**), `0029_novus_id_registry_permissions_pg18.sql` (**2**), and `0042_novus_id_database_restore_permission_pg18.sql` (**1**). Role abbreviations: `v`=`viewer`, `o`=`operator`, `sv`=`server_admin`, `a`=`admin`, `ga`=`global_admin`, `sa`=`system_admin`. *(Note: `db_manager` has zero direct entries below.)*

| Permission Key | Critical | Direct `role_permissions` (`effect='allow'`) | Migration / Notes |
| --- | :---: | --- | --- |
| `access.dashboard.view` | — | `v, o, sv, a, ga, sa` | `0014` · Step-up checked in `stepUpModules` |
| `platform.dashboard.view` | — | `v, o, a, ga, sa` | `0014` (`sv` inherits via `o`) |
| `access.identity.read` | — | `v, o, a, ga` | `0014` (`sa` inherits) |
| `access.identity.manage` | — | `a, ga` | `0014` (`sa` inherits) |
| `access.user.manage` | — | `a` | `0014` (`ga, sa` inherit) |
| `iam.role.manage` | — | `a, ga` | `0014` (`sa` inherits) |
| `infra.container.start` | — | `o, a` | `0014` |
| `infra.container.stop` | — | `o, a` | `0014` |
| `infra.container.restart` | — | `o, a` | `0014` |
| `platform.agents.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.instances.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.instances.write` | — | `o, sv, a, ga, sa` | `0014` |
| `platform.instances.admin` | — | `a, ga, sa` | `0014` · Checked by schedule & transfer workers |
| `instance.read` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.console` | — | `o, sv, a, ga, sa` | `0014` · PTY terminal access |
| `instance.files.read` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.files.write` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.power.start` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.power.stop` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.power.restart` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.power.kill` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.backups.read` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.backups.create` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.backups.restore` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.settings.read` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.settings.write` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.admin` | — | `a, ga, sa` | `0014` |
| `platform.vfs.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.vfs.write` | — | `o, sv, a, ga, sa` | `0014` |
| `platform.vfs.root` | **YES** | `a, ga, sa` | `0014` · Root filesystem scope |
| `platform.site.manage` | — | `o, sv, a, ga, sa` | `0014` |
| `platform.monitoring.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.incident.manage` | — | `o, a` | `0014` · IMS / status pages |
| `platform.backup.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.backup.create` | — | `o, a` | `0014` |
| `platform.backup.restore` | — | `a` | `0014` (`ga, sa` inherit) |
| `platform.database.manage` | — | `o, a, ga` | `0014` · Step-up checked in `stepUpModules` |
| `platform.database.backup.export` | — | `a, ga` | `0014` |
| `platform.database.backup.restore` | **YES** | `a, ga` | `0042` · Restore MariaDB artifact into new schema |
| `platform.settings.manage` | — | `a, ga, sa` | `0014` · Also gates `scheduler` in UI manifest |
| `platform.api_token.reveal` | **YES** | `a, ga, sa` | `0014` |
| `security.hub.view` | — | `a, ga, sa` | `0014` |
| `security.hub.rotate` | — | `a, ga, sa` | `0014` |
| `security.firewall.manage` | — | `a, ga, sa` | `0014` |
| `security.ssh.manage` | — | `a, ga, sa` | `0014` |
| `platform.registry.read` | — | *(none seeded)* | `0029` · Must be granted explicitly |
| `platform.registry.admin` | **YES** | *(none seeded)* | `0029` · Must be granted explicitly |
| `platform.matrix.read` | — | `v, o, a, ga, sa` | `0014` · UI/API deferred v1.1 |
| `platform.matrix.sync` | — | `o, a, ga, sa` | `0014` · UI/API deferred v1.1 |
| `platform.loader.manage` | — | `o, a, ga, sa` | `0014` · UI/API deferred v1.1 |
| `platform.loader.publish` | — | `o, a, ga, sa` | `0014` · UI/API deferred v1.1 |
| `platform.bots.read` | — | `v, o, sv, a, ga, sa` | `0014` · UI/API deferred v1.1 |
| `platform.bots.manage` | — | `o, sv, a, ga, sa` | `0014` · UI/API deferred v1.1 |

> **Important manifest difference:** `SGC-NOVUS/modules/*/module.json` still lists legacy string names (`platform.backups.read`, `platform.databases.manage`, `platform.users.manage`, `auth:login`, `ai:chat:invoke`). The authoritative enforcement keys inside PostgreSQL 18 and `novus-panel` are the **53 keys above**.

---

## 3. Sidebar Module Visibility Mapping (`allowedPanelModules`)

`core-go/internal/domains/security/delivery/http/handlers.go` computes `allowed_modules` returned by `/api/auth/permissions-manifest`:

| Module ID | Required Permission(s) (any match) |
| --- | --- |
| `dashboard` | `access.dashboard.view`, `view.dashboard` |
| `ims` | `platform.incident.manage` |
| `websites` | `platform.site.manage` |
| `dockers` | `platform.instances.{read,write,admin}`, `instance.read`, `instance.console` |
| `agents` | `platform.agents.read` |
| `files` | `platform.vfs.{read,write}` |
| `monitoring` | `platform.monitoring.read`, `platform.incident.manage` |
| `databases` | `platform.database.manage`, `platform.database.backup.export` |
| `security` | `security.hub.{view,rotate}`, `security.firewall.manage`, `security.ssh.manage` |
| `settings` | `platform.settings.manage` |
| `scheduler` | `platform.settings.manage` |
| `terminal` | `platform.terminal.access`, `instance.console` |
| `users` | `access.identity.{read,manage}` |
| `backups` | `platform.backup.{read,create,restore}` |
| `profile` | Always allowed (`panelRegistry.profile.module: null`) |

> Note: `terminal` is included in both `allowedPanelModules` and `allowedIdentityModules` for `platform.terminal.access` and `instance.console`. Live instance PTY access runs inside `/dockers/servers/:id` → **Console** (`InstanceConsole.vue`).

---

## 4. Dynamic OIM Policy Groups, VFS Rules & Access Orders

### Dynamic Policy Groups (`/api/iam/policy-group*`)
Configured under **System → Users → IAM**:
- Supports **priority** (`0..9999`), enabled/disabled toggles, role mappings, and policy bindings.
- Used to enforce **conditional IP allowlists** (VPN / office CIDR ranges) and **step-up MFA** on high-risk endpoints.
- System policy groups are protected (`iam_policy_group_system_protected`).

### VFS Path Access Rules (`vfs_access_rules`, `/api/iam/vfs-rules*`)
Fine-grained filesystem restrictions keyed by `(subject_type, subject_id, agent_id, path_prefix)`:
- `subject_type`: `user` or `role`
- `agent_id`: specific node UUIDv7 or `*`
- `mode`: `ro` (read-only) or `rw` (read-write)
- Enforced on top of `novus-agent`'s containment mode (`scoped_runtime` by default).

### Instance Subusers & Access Orders
- Instance owners/admins grant per-instance subuser access from `/dockers/servers/:id` → **Access** tab (`/api/instances/subusers/{grant,revoke}`).
- Regular users request elevated access from `/profile` → **Request Access** (`POST /api/users/orders/create`), reviewed by admins under `/users` → **Access Order Review Queue** (`all` / `pending` / `provisioned` / `denied`).

---

## 5. HTTP Status Codes & Step-Up MFA (`423 step_up_required`)

| HTTP Code | Meaning | User Action |
| --- | --- | --- |
| **`401 Unauthorized`** | Missing, expired, or invalid session cookie or API key | Sign in again at `/login` or check `Authorization: Bearer` token |
| **`403 Forbidden`** | Authenticated identity lacks required permission/scope | Request access via `/profile` or check assigned role & OIM policy |
| **`423 Locked` (`step_up_required`)** | Protected action requires fresh TOTP verification | Enter your current 6-digit TOTP code in the modal and retry |
