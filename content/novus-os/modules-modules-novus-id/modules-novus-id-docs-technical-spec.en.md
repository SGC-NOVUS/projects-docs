---
id: module-novus-id-technical-spec
cluster: novus-os
category: modules-modules-novus-id
order: 50
status: active-standalone
version: 1.1.0
title: NOVUS•ID SSO & OIDC Provider — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module novus-id.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/technical-spec.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO & OIDC Provider — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `novus-id` |
| **Version (`module.json` on disk)** | `1.1.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `identity` / `is_core=false` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\NovusId\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /sso`, `icon: key-round`, `order: 13`, `label: sidebar.novus_id`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/novus-id/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, NO-sig) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (standalone Go binary `novus-id` + `novusidadmin`)
- **Go domain(s):** `internal/domains/novusid` (24 Go files, 80 mux routes in standalone `cmd/novus-id`) + `internal/domains/novusidadmin` (10 Go files, 25 mux routes in `novus-panel`)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **71 paths**, **79 operations**

## 3. Declared Permissions

- `auth:login`
- `auth:users:read`
- `auth:sessions:write`

## 4. Verified Source File Inventory

### `src/Backend/` (37 files)

- `Modules/NovusId/module.json`
- `Modules/NovusId/Database/Migrations/2026_10_07_000001_novus_id_full_surface_pg18.sql`
- `Modules/NovusId/Http/novus_id_http.php`
- `Modules/NovusId/Http/Controllers/AccountClaimController.php`
- `Modules/NovusId/Http/Controllers/OidcServerController.php`
- `Modules/NovusId/Http/Controllers/SocialAuthController.php`
- `Modules/NovusId/Http/Controllers/SsoAdminController.php`
- `Modules/NovusId/Http/Controllers/SsoMailController.php`
- `Modules/NovusId/Http/Middleware/PkceValidationMiddleware.php`
- `Modules/NovusId/Http/Middleware/SsoClientAuthMiddleware.php`
- `Modules/NovusId/Providers/novus_id.php`
- `Modules/NovusId/Resources/js/components/AccountCompletionModal.vue`
- `Modules/NovusId/Resources/js/components/ClientEditorModal.vue`
- `Modules/NovusId/Resources/js/components/MailGatewayTab.vue`
- `Modules/NovusId/Resources/js/components/ProvidersConfigModal.vue`
- `Modules/NovusId/Resources/js/components/SsoDialog.vue`
- `Modules/NovusId/Resources/js/views/PasskeyEnrollView.vue`
- `Modules/NovusId/Resources/js/views/SsoAuthPublicView.vue`
- `Modules/NovusId/Resources/js/views/SsoPortalView.vue`
- `Modules/NovusId/Resources/js/views/SsoSettingsView.vue`
- `Modules/NovusId/Routes/api.php`
- `Modules/NovusId/Services/AccessManagerService.php`
- `Modules/NovusId/Services/AccountLinkingService.php`
- `Modules/NovusId/Services/ClientManagementService.php`
- `Modules/NovusId/Services/EmailDispatcherService.php`
- `Modules/NovusId/Services/IdentityProviderService.php`
- `Modules/NovusId/Services/IssuerTlsProvisioningService.php`
- `Modules/NovusId/Services/JwksTokenSignerService.php`
- `Modules/NovusId/Services/OidcServerService.php`
- `Modules/NovusId/Services/novus_id_services.php`
- *... and 7 more files*

### `src/Frontend/` (13 files)

- `entry.js`
- `novus-os-logo.webp`
- `style.css`
- `Auth/AppShell.vue`
- `Auth/GoLogin.vue`
- `Auth/style.css`
- `NovusId/components/ClientEditorModal.vue`
- `NovusId/components/MailGatewayTab.vue`
- `NovusId/components/ProvidersConfigModal.vue`
- `NovusId/utils/providerIcons.js`
- `NovusId/utils/ssoApi.js`
- `NovusId/views/SsoSettingsView.vue`
- `Views/auth.php`

### `database/` (2 files)

- `migrations/0002_novus_id_sso_oauth2_pg18.sql`
- `migrations/0003_novus_id_runtime_pg18.sql`

### `tests/` (1 files)

- `frontend-smoke.mjs`

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/.well-known/jwks.json` | GET /.well-known/jwks.json |
| `GET` | `/.well-known/openid-configuration` | GET /.well-known/openid-configuration |
| `GET` | `/api/novusid/admin/audit` | GET /api/novusid/admin/audit |
| `POST` | `/api/novusid/admin/audit/revoke-session` | POST /api/novusid/admin/audit/revoke-session |
| `GET` | `/api/novusid/admin/clients` | GET /api/novusid/admin/clients |
| `POST` | `/api/novusid/admin/clients/create` | POST /api/novusid/admin/clients/create |
| `POST` | `/api/novusid/admin/clients/delete` | POST /api/novusid/admin/clients/delete |
| `DELETE` | `/api/novusid/admin/clients/logo` | DELETE /api/novusid/admin/clients/logo |
| `POST` | `/api/novusid/admin/clients/logo/fetch` | POST /api/novusid/admin/clients/logo/fetch |
| `POST` | `/api/novusid/admin/clients/logo/upload` | POST /api/novusid/admin/clients/logo/upload |
| `POST` | `/api/novusid/admin/clients/rotate-secret` | POST /api/novusid/admin/clients/rotate-secret |
| `POST` | `/api/novusid/admin/clients/update` | POST /api/novusid/admin/clients/update |
| `GET`, `POST` | `/api/novusid/admin/external` | Read dynamic external OIDC SSO configuration from panel_settings |
| `POST` | `/api/novusid/admin/external/probe` | Probe an external OIDC issuer discovery endpoint |
| `GET` | `/api/novusid/admin/mail-gateways` | GET /api/novusid/admin/mail-gateways |
| `POST` | `/api/novusid/admin/mail-gateways/save` | POST /api/novusid/admin/mail-gateways/save |
| `POST` | `/api/novusid/admin/mail-gateways/test` | POST /api/novusid/admin/mail-gateways/test |
| `GET` | `/api/novusid/admin/overview` | GET /api/novusid/admin/overview |
| `GET` | `/api/novusid/admin/providers` | GET /api/novusid/admin/providers |
| `POST` | `/api/novusid/admin/providers/save` | POST /api/novusid/admin/providers/save |
| `POST` | `/api/novusid/admin/settings` | POST /api/novusid/admin/settings |
| `GET`, `POST` | `/api/sso/clients` | GET /api/sso/clients |
| `POST` | `/api/sso/clients/delete` | POST /api/sso/clients/delete |
| `POST` | `/api/sso/clients/secret` | POST /api/sso/clients/secret |
| `POST` | `/api/sso/clients/update` | POST /api/sso/clients/update |
| `GET` | `/api/sso/overview` | GET /api/sso/overview |
| `POST` | `/api/sso/settings` | POST /api/sso/settings |
| `GET` | `/api/v1/account/applications` | List connected OAuth applications |
| `POST` | `/api/v1/account/applications/revoke` | Revoke an OAuth application grant and its tokens |
| `GET` | `/api/v1/account/audit` | List recent account security audit events with IP and device summary |
| `GET` | `/api/v1/account/identities` | List linked social identities and available providers |
| `POST` | `/api/v1/account/identities/link/{provider}` | Start linking a social identity provider to the authenticated account |
| `POST` | `/api/v1/account/identities/unlink` | Unlink a social identity provider (blocks removing last login method) |
| `DELETE` | `/api/v1/account/identities/{provider}` | Unlink a social identity provider (blocks removing last login method) |
| `GET`, `POST` | `/api/v1/account/oauth-apps` | List self-service owned OAuth2 applications for the current user |
| `POST` | `/api/v1/account/oauth-apps/delete` | Delete an owned OAuth2 application |
| `POST` | `/api/v1/account/oauth-apps/rotate-secret` | Rotate client secret for an owned OAuth2 application |
| `POST` | `/api/v1/account/oauth-apps/update` | Update redirect URIs or metadata for an owned OAuth2 application |
| `GET` | `/api/v1/account/overview` | Full NOVUS-ID account overview (profile, linked identities, passkeys, sessions, apps, audit) |
| `GET` | `/api/v1/account/passkeys` | List active WebAuthn passkeys for the account |
| `POST` | `/api/v1/account/passkeys/delete` | Revoke a passkey (blocks removing last login method) |
| `POST` | `/api/v1/account/passkeys/register/finish` | Complete WebAuthn passkey registration |
| `POST` | `/api/v1/account/passkeys/register/options` | Begin WebAuthn passkey registration |
| `DELETE` | `/api/v1/account/passkeys/{credential_id}` | Revoke a passkey (blocks removing last login method) |
| `POST` | `/api/v1/account/password` | Change account password with step-up MFA verification |
| `GET`, `PATCH`, `POST` | `/api/v1/account/profile` | Read NOVUS-ID account profile |
| `GET` | `/api/v1/account/sessions` | List active account sessions with real IP and parsed device metadata |
| `POST` | `/api/v1/account/sessions/revoke` | Revoke a specific session |
| `POST` | `/api/v1/account/sessions/revoke-others` | Revoke all sessions other than the current session |
| `POST` | `/api/v1/account/totp/confirm` | Confirm TOTP enrollment and issue 10 one-time recovery codes |
| `POST` | `/api/v1/account/totp/disable` | Disable TOTP and clear recovery codes with step-up verification |
| `POST` | `/api/v1/account/totp/recovery-codes/regenerate` | Regenerate 10 one-time recovery codes with step-up verification |
| `POST` | `/api/v1/account/totp/reset` | Atomically reset TOTP secret and regenerate recovery codes |
| `GET`, `POST` | `/api/v1/account/totp/setup` | Initialize TOTP enrollment secret and challenge |
| `GET`, `POST` | `/auth/complete-profile` | GET /auth/complete-profile |
| `POST` | `/auth/complete-profile/send-otp` | POST /auth/complete-profile/send-otp |
| `POST` | `/auth/complete-profile/verify-otp` | POST /auth/complete-profile/verify-otp |
| `GET` | `/auth/gateway` | GET /auth/gateway |
| `POST` | `/auth/login` | POST /auth/login |
| `GET` | `/auth/login/{provider}` | GET /auth/login/{provider} |
| `POST` | `/auth/passkey/login` | POST /auth/passkey/login |
| `POST` | `/auth/passkey/options` | POST /auth/passkey/options |
| `GET` | `/auth/social/callback` | GET /auth/social/callback |
| `GET` | `/auth/social/providers` | GET /auth/social/providers |
| `GET` | `/auth/social/redirect` | GET /auth/social/redirect |
| `GET` | `/auth/ui` | GET /auth/ui |
| `GET` | `/oauth/authorize` | GET /oauth/authorize |
| `GET` | `/oauth/consent` | GET /oauth/consent |
| `POST` | `/oauth/revoke` | POST /oauth/revoke |
| `POST` | `/oauth/token` | POST /oauth/token |
| `GET`, `POST` | `/oauth/userinfo` | GET /oauth/userinfo |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Release archive `releases/novus-id/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- Nested legacy manifest `src/Backend/Modules/NovusId/module.json` still declares `version: 0.1.0` (`beta`).
- Duplicate Vue components exist between `src/Backend/Modules/NovusId/Resources/js/` and `src/Frontend/NovusId/`.
- Permission names in `module.json` use colon syntax (`auth:login`, `auth:users:read`, `auth:sessions:write`) instead of `platform.*`.
