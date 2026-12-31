---
id: module-profile-technical-spec
cluster: novus-os
category: modules-modules-profile
order: 50
status: active
version: 1.0.0
title: Operator Profile, Passkeys, API Keys & SSH Keys — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module profile.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/technical-spec.md
managed_by: sync_private_docs
---
# Operator Profile, Passkeys, API Keys & SSH Keys — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `profile` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `identity` / `is_core=true` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Profile\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | User menu (`route: /profile`, `icon: user`, `label: user_menu.profile`) |
| **Dependencies** | `users` (>=1.0.0) |
| **Release Artifacts (`releases/profile/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/profile` (6 Go files, 18 mux routes) + `internal/domains/security` (`GET /api/client/account` API key account helper)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **17 paths**, **18 operations**

## 3. Declared Permissions

- `platform.profile.read`
- `platform.profile.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (6 files)

- `Controllers/ProfileController.php`
- `Controllers/SshKeysController.php`
- `Http/identity_users_profile_http.php`
- `Routes/api_identity_profile_ssh.php`
- `Services/ProfileService.php`
- `Services/SshKeyService.php`

### `src/Frontend/` (8 files)

- `Profile/routes.ts`
- `Profile/style.css`
- `Profile/components/useProfile.js`
- `Profile/components/useProfileContext.js`
- `Profile/views/GoAPIKeys.vue`
- `Profile/views/GoPasskeys.vue`
- `Profile/views/ProfileIndex.vue`
- `Profile/views/ProfilePanelFeatureModule.vue`

### `database/` (0 files)

*(none)*

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET`, `POST` | `/api/client/account/ssh-keys` | GET /api/client/account/ssh-keys |
| `POST` | `/api/client/account/ssh-keys/delete` | POST /api/client/account/ssh-keys/delete |
| `POST` | `/api/client/account/ssh-keys/generate` | POST /api/client/account/ssh-keys/generate |
| `GET` | `/api/profile` | GET /api/profile |
| `POST` | `/api/profile/avatar` | POST /api/profile/avatar |
| `POST` | `/api/profile/avatar/clear` | POST /api/profile/avatar/clear |
| `GET` | `/api/profile/birthday-protocol` | GET /api/profile/birthday-protocol |
| `POST` | `/api/profile/password` | POST /api/profile/password |
| `POST` | `/api/profile/sessions/revoke` | POST /api/profile/sessions/revoke |
| `POST` | `/api/profile/sessions/revoke-others` | POST /api/profile/sessions/revoke-others |
| `POST` | `/api/profile/social/unlink` | POST /api/profile/social/unlink |
| `GET` | `/api/profile/sso/services` | GET /api/profile/sso/services |
| `POST` | `/api/profile/sso/services/revoke` | POST /api/profile/sso/services/revoke |
| `POST` | `/api/profile/steam/api-key` | POST /api/profile/steam/api-key |
| `POST` | `/api/profile/steam/api-key/clear` | POST /api/profile/steam/api-key/clear |
| `POST` | `/api/profile/update` | POST /api/profile/update |
| `POST` | `/api/profile/username` | POST /api/profile/username |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- `/api/client/account` is mapped to the `security` module OpenAPI slice (owned by `security/delivery/http/api_keys.go`), while SSH key paths under `/api/client/account/ssh-keys*` belong to `profile`.
