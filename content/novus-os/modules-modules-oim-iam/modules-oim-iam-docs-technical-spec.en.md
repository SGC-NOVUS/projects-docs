---
id: module-oim-iam-technical-spec
cluster: novus-os
category: modules-modules-oim-iam
order: 50
status: backend-only-in-modules
version: 1.0.0
title: OIM / IAM Access Governance — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module oim-iam.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/technical-spec.md
managed_by: sync_private_docs
---
# OIM / IAM Access Governance — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `oim-iam` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `identity` / `is_core=false` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\OimIam\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /iam`, `icon: fingerprint`, `order: 11`, `label: sidebar.oim`) |
| **Dependencies** | `users` (>=1.0.0) |
| **Release Artifacts (`releases/oim-iam/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active Go backend (`iam`) · Backend-only in `modules` tree
- **Go domain(s):** `internal/domains/iam` (10 Go files, 16 mux routes)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **16 paths**, **16 operations**

## 3. Declared Permissions

- `platform.iam.admin`
- `platform.access.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (42 files)

- `Modules/SecurityIAM/Http/access_iam_oim_http.php`
- `Modules/SecurityIAM/Http/auth_session_mfa_http.php`
- `Modules/SecurityIAM/Http/identity_users_profile_http.php`
- `Modules/SecurityIAM/Http/security_hub_entrance_http.php`
- `Modules/SecurityIAM/Http/security_runtime_http_http.php`
- `Modules/SecurityIAM/Http/sso_oidc_core_http.php`
- `Modules/SecurityIAM/Providers/access_iam_oim.php`
- `Modules/SecurityIAM/Providers/auth_session_mfa.php`
- `Modules/SecurityIAM/Providers/identity_users_profile.php`
- `Modules/SecurityIAM/Providers/security_core.php`
- `Modules/SecurityIAM/Providers/security_hub_entrance.php`
- `Modules/SecurityIAM/Providers/security_identity_provisioning_consumer.php`
- `Modules/SecurityIAM/Providers/security_identity_provisioning_service.php`
- `Modules/SecurityIAM/Providers/security_runtime_http.php`
- `Modules/SecurityIAM/Providers/sso_oidc_core.php`
- `Modules/SecurityIAM/Routes/api_iam_auth_sso.php`
- `Modules/SecurityIAM/Routes/api_identity_profile_ssh.php`
- `Modules/SecurityIAM/Routes/api_security_hub.php`
- `Modules/SecurityIAM/Routes/api_security_hub_2fa.php`
- `Modules/SecurityIAM/Routes/api_users.php`
- `Modules/SecurityIAM/Services/access_iam_oim_services.php`
- `Modules/SecurityIAM/Services/auth_session_mfa_services.php`
- `Modules/SecurityIAM/Services/identity_users_profile_services.php`
- `Modules/SecurityIAM/Services/security_core_services.php`
- `Modules/SecurityIAM/Services/security_identity_provisioning_consumer_services.php`
- `Modules/SecurityIAM/Services/security_identity_provisioning_service_services.php`
- `Modules/SecurityIAM/Services/security_runtime_http_services.php`
- `Modules/SecurityIAM/Services/sso_oidc_core_services.php`
- `Services/Access/AccessAuthService.php`
- `Services/Access/ApiKeyService.php`
- *... and 12 more files*

### `src/Frontend/` (1 files)

- `Oim/style.css`

### `database/` (2 files)

- `migrations/0004_novus_id_oim_pg18.sql`
- `migrations/0014_novus_id_iam_vfs_baseline_pg18.sql`

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/iam/overview` | GET /api/iam/overview |
| `GET` | `/api/iam/policy-group` | GET /api/iam/policy-group |
| `POST` | `/api/iam/policy-group/create` | POST /api/iam/policy-group/create |
| `POST` | `/api/iam/policy-group/delete` | POST /api/iam/policy-group/delete |
| `POST` | `/api/iam/policy-group/policy/toggle` | POST /api/iam/policy-group/policy/toggle |
| `POST` | `/api/iam/policy-group/role/toggle` | POST /api/iam/policy-group/role/toggle |
| `POST` | `/api/iam/policy-group/update` | POST /api/iam/policy-group/update |
| `GET` | `/api/iam/policy-groups` | GET /api/iam/policy-groups |
| `GET` | `/api/iam/role` | GET /api/iam/role |
| `POST` | `/api/iam/role/create` | POST /api/iam/role/create |
| `POST` | `/api/iam/role/delete` | POST /api/iam/role/delete |
| `POST` | `/api/iam/role/permission` | POST /api/iam/role/permission |
| `POST` | `/api/iam/role/update` | POST /api/iam/role/update |
| `GET` | `/api/iam/vfs-rules` | GET /api/iam/vfs-rules |
| `POST` | `/api/iam/vfs-rules/create` | POST /api/iam/vfs-rules/create |
| `POST` | `/api/iam/vfs-rules/delete` | POST /api/iam/vfs-rules/delete |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- `src/Frontend/Oim/style.css` is a 49-byte comment stub (no Vue components/views/routes inside this module directory).
- Legacy `src/Backend/Modules/SecurityIAM/` duplicates 85+ non-IAM routes across `auth`, `sso`, `security`, `users`, and `profile`.
