---
id: module-users-technical-spec
cluster: novus-os
category: modules-modules-users
order: 50
status: active
version: 1.0.0
title: User Directory & Account Lifecycle — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module users.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/technical-spec.md
managed_by: sync_private_docs
---
# User Directory & Account Lifecycle — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `users` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `core` / `is_core=true` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Users\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /users`, `icon: users`, `order: 10`, `label: sidebar.users`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/users/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/users` (20 mux routes)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **20 paths**, **20 operations**

## 3. Declared Permissions

- `platform.users.read`
- `platform.users.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (4 files)

- `Controllers/UsersController.php`
- `Models/User.php`
- `Routes/api_users.php`
- `Services/UsersService.php`

### `src/Frontend/` (7 files)

- `Users/routes.ts`
- `Users/style.css`
- `Users/components/useUsersAdmin.js`
- `Users/components/useUsersContext.js`
- `Users/components/usersQueryModel.js`
- `Users/views/UsersIndex.vue`
- `Users/views/UsersPanelFeatureModule.vue`

### `database/` (1 files)

- `migrations/0001_novus_control_plane_pg18.sql`

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/users` | GET /api/users |
| `GET` | `/api/users/audit` | GET /api/users/audit |
| `GET` | `/api/users/authenticators` | GET /api/users/authenticators |
| `GET` | `/api/users/chronology` | GET /api/users/chronology |
| `POST` | `/api/users/create` | POST /api/users/create |
| `GET` | `/api/users/get` | GET /api/users/get |
| `GET` | `/api/users/identities` | GET /api/users/identities |
| `POST` | `/api/users/impersonate` | POST /api/users/impersonate |
| `POST` | `/api/users/impersonate/stop` | POST /api/users/impersonate/stop |
| `GET` | `/api/users/orders` | GET /api/users/orders |
| `POST` | `/api/users/orders/approve` | POST /api/users/orders/approve |
| `POST` | `/api/users/orders/create` | POST /api/users/orders/create |
| `POST` | `/api/users/orders/deny` | POST /api/users/orders/deny |
| `POST` | `/api/users/reset-mfa` | POST /api/users/reset-mfa |
| `POST` | `/api/users/reset-totp` | POST /api/users/reset-totp |
| `POST` | `/api/users/role` | POST /api/users/role |
| `POST` | `/api/users/session/revoke` | POST /api/users/session/revoke |
| `GET` | `/api/users/sessions` | GET /api/users/sessions |
| `POST` | `/api/users/sessions/revoke-all` | POST /api/users/sessions/revoke-all |
| `POST` | `/api/users/toggle` | POST /api/users/toggle |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/users`.
