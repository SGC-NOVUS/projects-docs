---
id: user-guide-index
cluster: novus-os
category: panel-core-panel-core-manual
order: 10
status: active
version: 0.12.1-dev
title: NOVUS-OS Complete User Guide
description: Exhaustive role-based user manual covering every active route, navigation
  group, topbar control, modal, form field, validation rule, permission boundary,
  and caveat in NOVUS-OS.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/index.md
managed_by: sync_private_docs
---
# NOVUS-OS Complete User Guide

This guide documents **every active screen, tab, modal, form field, client-side validation rule, backend endpoint, role boundary, and known operational caveat** in **NOVUS-OS `0.12.1-dev`** (`agent-core` `v0.8.1-dev`, `installer` `v0.2.4-dev`, PostgreSQL `18`, embedded Vue 3.5 / Tailwind CSS 4.3 UI).

All hostnames (`panel.domain.com`, `id.domain.com`, `node1.domain.com`, `node2.domain.com`, `site.domain.com`, `admin@domain.com`, `security@domain.com`) are neutral placeholders.

> **Embedded Go build note:** When `panel-core` builds `core-go/web/dist` (`__NOVUS_INCLUDE_V11_MODULES__ = false`), the three deferred v1.1 modules (**Bots** `/services/bots`, **Loader Studio** `/network/loader-studio`, and **Matrices Editor** `/matrices`) are stripped from both `panelRegistry` and the `AppShell.vue` sidebar.

---

## 1. Shell Anatomy (`AppShell.vue`)

After authenticating at `https://panel.domain.com/login`, you work inside the persistent `AppShell.vue` layout consisting of the **Sidebar**, the **Top Utility Bar**, the **Workspace Viewport**, and **Global AppRoot Modals**.

### Top Utility Bar (`<Teleport to="#panel-topbar">`)

| Control | Behavior & State | Backing Endpoint / Event |
| --- | --- | --- |
| **Sidebar collapse toggle** | Collapses/expands navigation rail (auto-collapses below `1024px`) | Local UI state |
| **Node Selector** | Lists registered nodes and persists selection in `localStorage['sgc.selected_node']`; broadcasts `sgc:node-changed` so views refresh immediately | `GET /api/agents` |
| **Group / Route Eyebrow** | Shows active navigation group and screen title | Vue Router `meta.titleKey` |
| **Dockers Scope Chips** | Shown only when `activeRoute === 'dockers'`; switches between **Servers** (`/dockers/servers`) and **Services** (`/dockers/services`) | Vue Router |
| **Quick Search (`Ctrl/Cmd+K`)** | Keyboard-accessible modal jumping straight to routes and actions | Client-side index |
| **N.O.V.A. AI Toggle** | Opens floating assistant widget (`nova:toggle`, `modules/Nova/components/NovaWidget.vue`) | `POST /api/v1/ai/nova/chat` *(returns `503 nova_not_configured` if unconfigured)* |
| **Refresh Button** | Dispatches a refresh signal to reload the active screen | Custom event |
| **Notifications Dropdown** | Displays the latest 20 alerts, background job completions, and node events | `GET /api/dashboard/notifications?limit=20` |
| **Theme Mode Toggle** | Switches Light / Dark / System mode (`localStorage['sgc.mode']`) | CSS `data-mode` |
| **Language Selector** | Instant switch across **English (`en`)**, **Russian (`ru`)**, and **Ukrainian (`uk`)** (5,249 keys, full parity) | `vue-i18n` lazy bundle |

### Sidebar Navigation (5 Active Groups & Exact Route Map)

| Group | Item | Canonical Path | Legacy Redirect(s) | Route Scope (`meta.requiredScopes`) | Guide |
| --- | --- | --- | --- | --- | --- |
| **Overview** | Dashboard | `/` | `/dashboard` | `dashboard:read` | [Overview, Monitoring & IMS](overview-monitoring-ims.md) |
| **Overview** | IMS / Service Desk | `/service-desk` | `/ims` | `ims:read` | [Overview, Monitoring & IMS](overview-monitoring-ims.md) |
| **Overview** | Monitoring | `/monitoring` | — | `monitoring:read` | [Overview, Monitoring & IMS](overview-monitoring-ims.md) |
| **Infrastructure** | Nodes | `/nodes` | `/agents` | `agents:read` | [Infrastructure: Nodes, Docker & Websites](infrastructure-workflows.md) |
| **Infrastructure** | Dockers — Servers | `/dockers/servers` | `/dockers`, `/servers` | `dockers:read` | [Infrastructure: Nodes, Docker & Websites](infrastructure-workflows.md) |
| **Infrastructure** | Server Manage | `/dockers/servers/:id` | — | `dockers:read` | [Infrastructure: Nodes, Docker & Websites](infrastructure-workflows.md) |
| **Infrastructure** | Dockers — Services | `/dockers/services` | `/services` | `dockers:read` | [Infrastructure: Nodes, Docker & Websites](infrastructure-workflows.md) |
| **Infrastructure** | Websites (Network) | `/network` | `/websites` | `websites:read` | [Infrastructure: Nodes, Docker & Websites](infrastructure-workflows.md) |
| **Resources** | Databases | `/databases` | — | `databases:read` | [Resources: Databases, Files & Backups](resources-workflows.md) |
| **Resources** | Files (VFS & Cloud) | `/files` | — | `files:read` | [Resources: Databases, Files & Backups](resources-workflows.md) |
| **Resources** | Backups | `/backups` | — | `backups:read` | [Resources: Databases, Files & Backups](resources-workflows.md) |
| **System** | Users & IAM | `/users` | — | `users:read` | [System & Administration](administration.md) |
| **System** | Scheduler | `/scheduler` | — | `scheduler:read` | [System & Administration](administration.md) |
| **Administration** | Settings | `/settings` | — | `settings:read` | [System & Administration](administration.md) |
| **Administration** | Security | `/security` | — | `security:read` | [System & Administration](administration.md) |
| **Administration** | Terminal *(log viewer)* | `/terminal` | — | `terminal:read` | [System & Administration](administration.md) |
| *(Footer / User menu)* | Profile | `/profile` | — | None *(always accessible)* | [Account, NOVUS•ID & Auth](account-and-auth.md) |

### Sidebar Footer & Step-Up Unlock Dialog
- **Status dot:** indicates active connection to `novus-panel`.
- **Identity summary:** displays signed-in email/username and primary role.
- **Profile link:** opens `/profile`.
- **Sign out button:** calls `POST /api/auth/logout` and clears the `__Host-novus-session` cookie.
- **Step-up locked module buttons:** if `/api/auth/permissions-manifest` marks a module in `stepUpModules` (specifically `dashboard` for `access.dashboard.view` or `databases` for `platform.database.manage`), clicking it opens a native `<dialog>` prompting for a **6-digit TOTP code** (`pattern="[0-9]{6}"`, `maxlength="6"`, `required`) and submits `POST /api/auth/mfa/verify` with `{ "type": "totp", "payload": { "code": "123456" } }`.

### Global Root Modals (`App.vue`)
Two host-level modals stay mounted globally so any screen can open them via browser events:
- **OS Lifecycle Modal** (`OsLifecycleModal.vue`, event `novus:open-os-lifecycle`) — updates, packages, snapshots, policies, maintenance, Ubuntu Pro, licensing.
- **Node Network Quota Modal** (`NodeNetworkQuotaModal.vue`, event `novus:open-network-quota`) — WAN billing cycle day, quota limit, interface override.

### Deferred v1.1 Views (Excluded from Embedded Go Build)
| View | Route | Status |
| --- | --- | --- |
| **Bots** | `/services/bots` (`/bots`, `/applications`, `/applications/bots`) | Fail-closed in Go (`audit-go-openapi` blocks `/api/bots/telegram/*`) |
| **Loader Studio** | `/network/loader-studio` (`/loader`, `/apps`) | Fail-closed in Go (`audit-go-openapi` blocks `/api/loader/*`) |
| **Matrices Editor** | `/matrices` | UI/API deferred (`audit-go-openapi` blocks `/api/matrices*`); signed gRPC intent `matrix.deploy` remains active |

---

## 2. Role Quick-Start Paths

| Your Role | Start Here | Daily Workspaces |
| --- | --- | --- |
| **End User / Client (`https://id.domain.com/account`)** | [Account, NOVUS•ID & Auth](account-and-auth.md) | Account Portal, Passkeys, TOTP, Sessions, Self-Service OAuth2 Apps (`0082`) |
| **Viewer (`viewer`)** | [Roles & Access](roles-and-access.md) → [Overview, Monitoring & IMS](overview-monitoring-ims.md) | Dashboard, Monitoring, read-only resource views, Profile |
| **Operator (`operator`) / `server_admin`** | [Infrastructure](infrastructure-workflows.md) → [Resources](resources-workflows.md) | Nodes, Dockers, Websites/SSL, Files/VFS, Backups, Monitoring, Scheduler |
| **Database Admin (`db_manager`)** | [Roles & Access](roles-and-access.md) *(grant note!)* → [Resources](resources-workflows.md) | Databases (`/databases`), exports, mTLS `restore/copy` |
| **Administrator (`admin` / `global_admin` / `system_admin`)** | [Administration](administration.md) → [End-to-End Journeys](end-to-end-journeys.md) | Users/IAM, Settings, External vs Own IdP SSO, Security, Nodes/`UpdateAgent` |

---

## 3. Chapter Directory

1. **[Account, NOVUS•ID & Authentication](account-and-auth.md)** — Panel `/login`, `novus-id` OIDC lifetimes (`2m`/`5m`/`24h`), Account Portal (`https://id.domain.com/account`), all `/api/v1/account/*` endpoints, 10 recovery codes, social providers, self-service OAuth2 apps (`0082`, exact DB rules & quota 10), `GoPasskeys.vue`, `GoAPIKeys.vue`, Profile 5 tabs, and SSH keys.
2. **[Roles, Permissions & Access Control](roles-and-access.md)** — All 7 seeded roles, exact inheritance table, **complete catalog of all 53 seeded permissions** (`0014`, `0029`, `0042`), `db_manager` direct-grant warning, `allowedPanelModules` mapping (including `terminal`), dynamic OIM policy groups, VFS rules, and HTTP `423 step_up_required`.
3. **[Overview, Monitoring & IMS](overview-monitoring-ims.md)** — Dashboard customizable grid, Monitoring targets/modals/validation ranges (`interval_sec`, `timeout_ms`, thresholds), status page builder, incident publisher, public widgets, WAN cycles, IMS modal fields, and `service-desk` stub clarification.
4. **[Infrastructure: Nodes, Docker & Websites](infrastructure-workflows.md)** — Nodes screen, remote SSH/API installer modal, `NodeNetworkQuotaModal`, all 7 `OsLifecycleModal` tabs, `UpdateAgent`, Dockers 3-step & 4-step wizards (exact slider ranges), all 10 `ServerManage.vue` tabs, **live PTY console path (`InstanceConsole.vue`)**, Steam GSLT/Workshop, preserving reinstall, cross-node transfer flags, Websites 4 primary tabs + 20 manage sub-tabs + 6 global settings sub-tabs, DNS/SSL/PHP-FPM/Supervisor, and Nginx conflict guard.
5. **[Resources: Databases, Files & Backups](resources-workflows.md)** — Databases 2 tabs + `GoDatabases.vue` Go-only operations wrapper (UUID/name/TOTP validation, mTLS `restore/copy` + status polling), Files VFS multi-window workspace, Monaco editor, chunked & direct HTTPS uploads, cloud explorer, archive limits, SFTP (`:2022`), Backups 4 tabs + 10 modals (Rclone Crypt Zero-Knowledge, retention bounds, plan fields, dispatch components), and `GoRestoreDrill.vue`.
6. **[System & Administration](administration.md)** — Users directory, access order queue, IAM role/policy/VFS editors, Scheduler 2 tabs + 3 modals + Script Hub, Settings 9 tabs (`core`, `appearance`, `nomenclature`, `integrations`, `notifications`, `nodes`, `users`, `security`, `sso`) with exact numeric ranges, `SsoSettingsView.vue` / `ClientEditorModal.vue`, `enforce_panel_login`, `?local=1`, Security 3 tabs (UFW/Fail2Ban/SSH), and **standalone `/terminal` behavior (`pty_instance_required`)**.
7. **[End-to-End Journeys](end-to-end-journeys.md)** — Four full start-to-finish walkthroughs from clean VPS to HTTPS site, Docker/game server with Restore Drill, multi-node corporate SSO, and incident recovery + key rotation.
