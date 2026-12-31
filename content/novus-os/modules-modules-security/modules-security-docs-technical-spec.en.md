---
id: module-security-technical-spec
cluster: novus-os
category: modules-modules-security
order: 50
status: active
version: 1.0.0
title: Security Hub, Auth, Firewall & Master Key — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module security.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/technical-spec.md
managed_by: sync_private_docs
---
# Security Hub, Auth, Firewall & Master Key — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `security` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `security` / `is_core=true` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Security\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /security`, `icon: shield-check`, `order: 14`, `label: sidebar.security`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/security/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/security` (23 Go files; 19 `/api/security/*` + 34 `/api/auth/*` + `GET /api/client/account`)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **54 paths**, **55 operations**

## 3. Declared Permissions

- `platform.security.read`
- `platform.security.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (29 files)

- `Controllers/SecurityController.php`
- `Controllers/SecurityHubController.php`
- `Routes/api_security_hub.php`
- `Routes/api_security_hub_2fa.php`
- `Services/Security/Bip39Service.php`
- `Services/Security/BlindIndexService.php`
- `Services/Security/BruteForceProtector.php`
- `Services/Security/CloudflareKmsDeployerService.php`
- `Services/Security/Encrypter.php`
- `Services/Security/EnvelopeEncryptionService.php`
- `Services/Security/Fail2BanManager.php`
- `Services/Security/FirewallManager.php`
- `Services/Security/IntegrationSecretService.php`
- `Services/Security/MasterKeyManagerFactory.php`
- `Services/Security/PermissionGuard.php`
- `Services/Security/SecretsManagerService.php`
- `Services/Security/SecretsRotationService.php`
- `Services/Security/SecurityEntranceService.php`
- `Services/Security/SecurityRuntimeService.php`
- `Services/Security/SshManager.php`
- `Services/Security/SudoGuard.php`
- `Services/Security/TwoFactorGate.php`
- `Services/Security/MasterKey/AppArmorProfileService.php`
- `Services/Security/MasterKey/CloudflareZeroDiskKmsMasterKeyBackend.php`
- `Services/Security/MasterKey/HardwareFingerprintService.php`
- `Services/Security/MasterKey/HybridAutoUnsealMasterKeyBackend.php`
- `Services/Security/MasterKey/MasterKeyBackendInterface.php`
- `Services/Security/MasterKey/ProcessMemoryGuardService.php`
- `Services/Security/MasterKey/Tpm2SealedMasterKeyBackend.php`

### `src/Frontend/` (3 files)

- `Security/routes.ts`
- `Security/style.css`
- `Security/views/SecurityIndex.vue`

### `database/` (0 files)

*(none)*

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/auth/api-keys` | GET /api/auth/api-keys |
| `POST` | `/api/auth/api-keys/delete` | POST /api/auth/api-keys/delete |
| `POST` | `/api/auth/api-keys/generate` | POST /api/auth/api-keys/generate |
| `POST` | `/api/auth/api-keys/revoke` | POST /api/auth/api-keys/revoke |
| `POST` | `/api/auth/login` | Sign in to the panel |
| `GET` | `/api/auth/login/{provider}` | GET /api/auth/login/{provider} |
| `POST` | `/api/auth/logout` | Clear browser session |
| `GET` | `/api/auth/me` | Read the current session user |
| `POST` | `/api/auth/mfa/challenge` | POST /api/auth/mfa/challenge |
| `POST` | `/api/auth/mfa/enroll` | POST /api/auth/mfa/enroll |
| `GET` | `/api/auth/mfa/profile` | GET /api/auth/mfa/profile |
| `POST` | `/api/auth/mfa/register` | POST /api/auth/mfa/register |
| `POST` | `/api/auth/mfa/remove` | POST /api/auth/mfa/remove |
| `POST` | `/api/auth/mfa/verify` | POST /api/auth/mfa/verify |
| `POST` | `/api/auth/panel/login` | POST /api/auth/panel/login |
| `GET` | `/api/auth/panel/me` | GET /api/auth/panel/me |
| `POST` | `/api/auth/panel/totp/verify` | POST /api/auth/panel/totp/verify |
| `POST` | `/api/auth/passkeys/list` | List active Go passkeys for the current account |
| `POST` | `/api/auth/passkeys/login` | Sign in with a passkey and TOTP |
| `POST` | `/api/auth/passkeys/login/options` | Begin passkey sign-in |
| `POST` | `/api/auth/passkeys/register` | Complete Go passkey registration |
| `POST` | `/api/auth/passkeys/register/options` | Begin Go passkey registration |
| `POST` | `/api/auth/passkeys/revoke` | Revoke a Go passkey owned by the current account |
| `POST` | `/api/auth/passkeys/verify` | Verify a registered passkey in the current session |
| `POST` | `/api/auth/passkeys/verify/options` | Begin passkey verification for the current session |
| `POST` | `/api/auth/password` | POST /api/auth/password |
| `GET` | `/api/auth/permissions-manifest` | GET /api/auth/permissions-manifest |
| `GET` | `/api/auth/social/callback` | GET /api/auth/social/callback |
| `GET` | `/api/auth/social/providers` | GET /api/auth/social/providers |
| `GET` | `/api/auth/social/redirect` | GET /api/auth/social/redirect |
| `POST` | `/api/auth/social/unlink` | POST /api/auth/social/unlink |
| `GET`, `POST` | `/api/auth/sso/callback` | GET /api/auth/sso/callback |
| `POST` | `/api/auth/sso/mfa` | Complete panel local 2FA challenge after NOVUS-ID SSO callback |
| `GET` | `/api/auth/sso/start` | GET /api/auth/sso/start |
| `GET` | `/api/client/account` | Read the account bound to a Go API key |
| `POST` | `/api/security/2fa/callback` | POST /api/security/2fa/callback |
| `GET` | `/api/security/2fa/status` | GET /api/security/2fa/status |
| `GET` | `/api/security/entrance` | GET /api/security/entrance |
| `POST` | `/api/security/entrance/save` | POST /api/security/entrance/save |
| `GET` | `/api/security/fail2ban/jails` | GET /api/security/fail2ban/jails |
| `GET` | `/api/security/fail2ban/status` | GET /api/security/fail2ban/status |
| `POST` | `/api/security/fail2ban/unban` | POST /api/security/fail2ban/unban |
| `POST` | `/api/security/firewall/add` | POST /api/security/firewall/add |
| `POST` | `/api/security/firewall/disable` | POST /api/security/firewall/disable |
| `POST` | `/api/security/firewall/enable` | POST /api/security/firewall/enable |
| `POST` | `/api/security/firewall/remove` | POST /api/security/firewall/remove |
| `GET` | `/api/security/firewall/status` | GET /api/security/firewall/status |
| `GET` | `/api/security/hub` | GET /api/security/hub |
| `POST` | `/api/security/hub/cloudflare-kms/deploy` | POST /api/security/hub/cloudflare-kms/deploy |
| `POST` | `/api/security/hub/init-master-key` | POST /api/security/hub/init-master-key |
| `GET` | `/api/security/hub/master-key/health` | GET /api/security/hub/master-key/health |
| `POST` | `/api/security/hub/recovery-key` | POST /api/security/hub/recovery-key |
| `POST` | `/api/security/secrets/rotate` | POST /api/security/secrets/rotate |
| `GET` | `/api/security/ssh/config` | GET /api/security/ssh/config |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- `modules/security/docs/legacy/` contains two historical Russian Markdown files (excluded from public export by `projects-docs`).
- TPM2 sealing (`tier3_tpm2_hardware_sealing`) referenced in legacy PHP classes is **not implemented** in `novus-installer` Go bootstrap.
