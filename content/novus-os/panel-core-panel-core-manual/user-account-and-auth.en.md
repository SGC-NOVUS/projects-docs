---
id: user-account-and-auth
cluster: novus-os
category: panel-core-panel-core-manual
order: 20
status: active
version: 0.12.1-dev
title: Account, NOVUS•ID & Authentication
description: Exhaustive guide to /login, standalone novus-id OIDC lifetimes and routes,
  the Account Portal, TOTP/Passkeys, social linking, self-service OAuth2 apps (0082),
  Panel /profile (all 5 tabs), API keys, and SSH keys.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/account-and-auth.md
managed_by: sync_private_docs
---
# Account, NOVUS•ID & Authentication

Every NOVUS-OS user has an immutable internal **UUIDv7** (`nid_id`) and a human-readable monotonic **`NID-`** public identifier (for example, **`NID-0000000`**, always reserved by `novus-installer` `v0.2.4-dev+` for the initial `global_admin` account).

Authentication spans two surfaces:
1. **Panel Sign-In & Profile** (`https://panel.domain.com/login` and `/profile`, served by `novus-panel`).
2. **Standalone NOVUS•ID OIDC Provider & Account Portal** (`https://id.domain.com`, loopback `127.0.0.1:18086`, served by `novus-id`).

---

## 1. Panel Sign-In (`https://panel.domain.com/login`, `GoLogin.vue`)

The Go server injects feature flags into `/login` (`data-passkeys="enabled"`, `data-sso="enabled"`, `data-sso-only="enabled"` when enforced) and applies zero-flash theming (`localStorage['sgc.mode']`: `light` / `dark` / `system`) plus language switcher (`en` / `ru` / `uk`).

### Available Sign-In Flows

| Mode | Form Fields & Client Validation | Endpoint(s) |
| --- | --- | --- |
| **Password (+ conditional TOTP)** | `login` (`required`, `maxlength=191`), `password` (`required`); if 2FA active: `totp` (`inputmode="numeric"`, `pattern="[0-9]{6}"`, `maxlength=6`, `required`) | `POST /api/auth/login` |
| **WebAuthn Passkey** | Uses browser `PublicKeyCredential.parseRequestOptionsFromJSON`. Mandatory for accounts holding **`system_admin`** (`identity_mfa_unavailable` otherwise). | `POST /api/auth/passkeys/login/options`, `POST /api/auth/passkeys/login` |
| **SSO Redirect** | Redirects to `novus-id` or configured External OIDC provider using Authorization Code + PKCE `S256` | `GET /api/auth/sso/start` → `GET /api/auth/sso/callback` |
| **SSO MFA Step (`?step=mfa`)** | Completes TOTP verification after external SSO callback | `POST /api/auth/sso/mfa` |
| **Session Verification** | Loads authenticated identity profile on page bootstrap | `GET /api/auth/me` |

### Enforced SSO & Break-Glass Bypass (`?local=1`)
When `enforce_panel_login` (`panel_settings`, hot-reloaded) or `NOVUS_SSO_ONLY=true` is enabled, hitting `/login` redirects automatically to `/api/auth/sso/start` **unless** one of these query flags is present:
- **`?local=1`** — emergency local login bypass (keep this URL in your team runbook!)
- **`?sso=failed`** — displays the login form with error feedback instead of looping
- **`?step=mfa`** — renders the SSO MFA verification step

---

## 2. Standalone NOVUS•ID OIDC Provider (`https://id.domain.com`)

### Protocol Parameters (`internal/domains/novusid/protocol.go`)

| Parameter | Value |
| --- | --- |
| **Signing algorithm** | `RS256` (private key `/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) |
| **PKCE method** | `S256` |
| **Authorization code lifetime** | **`2 minutes`** |
| **Access token lifetime** | **`5 minutes`** |
| **Refresh token lifetime** | **`24 hours`** |
| **Supported scopes** | `openid`, `profile`, `email`, `account.manage` |
| **Supported grant types** | `authorization_code`, `refresh_token`, `client_credentials` |
| **Token endpoint auth methods** | `client_secret_basic`, `client_secret_post`, `none` |
| **Seeded trusted system clients (`0002`)** | `novus-panel` (`public`, redirect `["/api/auth/sso/callback"]`, scopes `openid profile email roles`), `novus-life` (`confidential`, allows `client_credentials`) |
| **External `/health` access** | Blocked by Nginx (`404`); query `http://127.0.0.1:18086/health` locally |

### OIDC & Hosted Browser Routes

| Surface | Route(s) | Notes |
| --- | --- | --- |
| **Discovery & JWKS** | `GET /.well-known/openid-configuration`, `GET /.well-known/jwks.json` | Includes retired keys from `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS` during rotation |
| **OAuth 2.0 endpoints** | `GET|POST /oauth/authorize`, `GET|POST /oauth/consent`, `POST /oauth/token`, `POST /oauth/revoke`, `GET|POST /oauth/userinfo`, `GET|POST /oauth/logout` | Protocol errors return `{"error": "<code>"}` |
| **Sign-in & Gateway** | `GET|POST /login`, `GET /auth/ui`, `POST /auth/login`, `POST /auth/passkey/{options,login}`, `GET /auth/gateway` | Root `GET /` redirects to `NOVUS_ID_PUBLIC_SITE` |
| **Self-Registration** | `GET|POST /register` | Mounted **only** when `NOVUS_ID_REGISTRATION_ENABLED=true` |
| **Profile Completion** | `GET|POST /auth/complete-profile`, `POST /auth/complete-profile/{send-otp,verify-otp}` | Used after social sign-in if email/profile is incomplete |
| **Password Recovery** | `GET|POST /auth/recovery`, `POST /auth/recovery/{send-otp,reset}` | Requires configured mail gateway; fallback CLI: `novus-id recover-panel-password <NID>` |
| **Social Auth** | `GET /auth/social/providers`, `GET /auth/login/{provider}`, `GET /auth/social/link/{provider}`, `GET /auth/social/redirect`, `GET /auth/social/callback` | Supported providers: `telegram`, `steam`, `google`, `discord`, `github`, `microsoft`, `gitlab`, `apple`, `custom_oidc` |
| **Account Portal Pages** | `GET /account`, `POST /account/password`, `POST /account/sessions/revoke`, `POST /account/applications/revoke`, `GET|POST /account/totp`, `POST /account/totp/disable`, `GET /account/passkeys/enroll` | Requires active `__Host-novus_id_session` cookie |
| **Assets** | `GET /assets/clients/{client_id}/logo`, `GET /assets/novus-id-mark.png`, `GET /favicon.ico` | Client logos stored in `oauth_clients.logo_data` (`0076`) |

---

## 3. Account Portal Self-Service JSON API (`/api/v1/account/*`)

Authenticate with either a Bearer token carrying scope **`account.manage`** or the `__Host-novus_id_session` cookie. **State-changing requests strictly require `Origin` matching `NOVUS_ID_ISSUER`.** Responses use `{"ok": true, "data": ...}` or `{"ok": false, "error": {"code": ..., "message": ...}}`.

| Feature | Endpoint(s) | Exact Rules & Validation |
| --- | --- | --- |
| **Overview** | `GET /api/v1/account/overview` | Returns `profile`, `identities`, `available_providers`, `passkeys`, `sessions`, `applications`, and `audit` |
| **Profile** | `GET|PATCH|POST /api/v1/account/profile` | `display_name` (`<= 191`), `avatar_url` (`http`/`https`, `<= 1024`), `language_pref` (`en` \| `ru` \| `uk`), `email` (switches between verified canonical aliases only) |
| **Password** | `POST /api/v1/account/password` | Length **`12–72` bytes**; requires **`totp` or `recovery_code` step-up** |
| **TOTP & Recovery Codes** | `GET|POST /api/v1/account/totp/setup`, `POST /api/v1/account/totp/{confirm,reset,disable}`, `POST /api/v1/account/totp/recovery-codes/regenerate` | Generates **10 one-time recovery codes** formatted `XXXX-XXXX` (alphabet `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` — unambiguous, no `0`/`O`/`1`/`I`) |
| **Passkeys** | `GET /api/v1/account/passkeys`, `POST /api/v1/account/passkeys/register/{options,finish}`, `DELETE /api/v1/account/passkeys/{credential_id}`, `POST /api/v1/account/passkeys/delete` | Register at least **two** Passkeys on privileged accounts |
| **Social Identities** | `GET /api/v1/account/identities`, `POST /api/v1/account/identities/link/{provider}`, `DELETE /api/v1/account/identities/{provider}`, `POST /api/v1/account/identities/unlink` | Unlinking your last login method fails with `cannot_unlink_last_method` |
| **Sessions** | `GET /api/v1/account/sessions`, `POST /api/v1/account/sessions/{revoke,revoke-others}` | Revoking others preserves the active session |
| **Connected Apps** | `GET /api/v1/account/applications`, `POST /api/v1/account/applications/revoke` | Immediately invalidates OAuth grants for that app |
| **Audit Feed** | `GET /api/v1/account/audit?limit=` | `limit` clamped to `1..100` (default `50`) |
| **Owned OAuth2 Apps (`0082`)** | `GET|POST /api/v1/account/oauth-apps`, `POST /api/v1/account/oauth-apps/{update,rotate-secret,delete}` | See Section 4 below |

---

## 4. Self-Service Owned OAuth2 Applications (Migration `0082`)

Regular users and external developers can register their own OAuth 2.0 / OIDC applications directly from **Account Portal → OAuth Apps** (`/api/v1/account/oauth-apps*`).

### Exact Database & Security Constraints (`0002` + `0076` + `0082`)

| Field / Rule | Constraint |
| --- | --- |
| **Per-user quota** | Maximum **`10`** owned apps per `owner_user_id` (exceeding raises **`oauth_app_limit_reached`**) |
| **Generated `client_id`** | Prefix **`nid_app_`** + 24 hex characters (unique, `VARCHAR(64)`) |
| **Generated `client_secret`** | Prefix **`nsec_`** + 48 hex characters — **shown once** on create and rotate; stored as **bcrypt cost 10** (`client_secret_hash`) |
| **Application `client_name`** | Max **`120` runes** at API layer (`VARCHAR(191)` in DB) |
| **`redirect_uris`** | Max **`8` URIs**, each **HTTPS-only**, max **`512` chars**, **no userinfo (`user:pass@`)**, **no `#fragment`** |
| **Fixed `client_type`** | Always **`confidential`** |
| **Fixed `allowed_grant_types`** | Always **`["authorization_code", "refresh_token"]`** |
| **Fixed `allowed_scopes`** | Always **`["openid", "profile", "email"]`** |
| **Consent screen (`is_trusted`)** | Enforced by SQL `CHECK (owner_user_id IS NULL OR is_trusted = false)` — users **always** see the consent prompt |
| **Logo storage (`0076`)** | `logo_data` (`BYTEA`), `logo_mime`, `logo_updated_at` served at `/assets/clients/{client_id}/logo` |
| **DB least-privilege boundary** | Runtime role `novus_id` is **SELECT-only** on `oauth_clients`; mutations run strictly through four `SECURITY DEFINER` functions: `novus_id_{create,update,rotate,delete}_owned_oauth_client` |
| **Cascade delete** | `owner_user_id REFERENCES users(nid_id) ON DELETE CASCADE` |

### Integration Steps for an Owned App
1. Create the app in **Account Portal → OAuth Apps** and copy `nid_app_...` and `nsec_...` immediately.
2. Point your OIDC library to `https://id.domain.com/.well-known/openid-configuration`.
3. Send users through `/oauth/authorize` with `response_type=code`, `scope=openid profile email`, `state`, and **PKCE `code_challenge_method=S256`**.
4. Exchange `code` at `POST /oauth/token` using `client_secret_basic` or `client_secret_post` plus `code_verifier` (remember auth codes expire in **`2 minutes`**).
5. Rotate `nsec_...` via **Rotate Secret** if exposed — the old secret is invalidated immediately.

---

## 5. Panel Profile Screen (`/profile`, `ProfilePanelFeatureModule.vue`)

Always accessible to every authenticated panel user (`panelRegistry.profile.module: null`).

### The 5 Profile Tabs
1. **`overview`** — identity metadata (`NID`, display name, username, `contact_email`, `date_of_birth`, avatar, Steam API key).
   - **Validation:** Avatar accepts `image/png`, `image/jpeg`, `image/webp`; `username` matches `^[a-zA-Z0-9_.-]{3,32}$`; Steam ID formats match `^\d{8,20}$` or `^steam\s+\d{8,20}$`.
   - **Modals:** `profile-username-modal` (`POST /api/profile/username`), `profile-access-request-modal` (submits permission order via `POST /api/users/orders/create` with `permission_key`, `instance_nids`, `instance_types`, `owner_only`, `shared_only`, `justification`).
2. **`security`** — password change modal (`profile-password-modal`: `currentPassword`, `newPassword`, `confirmPassword`), TOTP enrollment/removal (`mfaState.{totpCode,emailCode}` numeric `maxlength=8`), plus two **Go-runtime-only** widgets:
   - **`GoPasskeys.vue`** — list, register, and revoke WebAuthn Passkeys (requires **6-digit TOTP `[0-9]{6}`** to authorize mutations).
   - **`GoAPIKeys.vue`** — create and revoke personal Bearer API keys (`name` `required`, `maxlength=120`; `days` TTL; **6-digit TOTP `[0-9]{6}`** required). Copy the token immediately; send as `Authorization: Bearer <TOKEN>`.
3. **`sessions`** — inspect active sessions, revoke individual session (`POST /api/profile/sessions/revoke`), or revoke all other sessions (`POST /api/profile/sessions/revoke-others`).
4. **`social`** — view/unlink linked social identities (`POST /api/profile/social/unlink`) and authorized SSO services (`/api/profile/sso/services`, `/revoke`). Unlinking the last login method returns `cannot_unlink_last_login_method`.
5. **`chronology`** — personal activity and login history.

### Personal SSH Keys (`/api/client/account/ssh-keys*`)
List, add, generate, and delete personal SSH public keys associated with your account (managed by `internal/domains/profile`). Always store generated private keys offline.

### Complete Profile Endpoint Surface
`/api/profile` (`GET`), `/update`, `/avatar`, `/avatar/clear`, `/birthday-protocol`, `/password`, `/username`, `/sessions/revoke`, `/sessions/revoke-others`, `/social/unlink`, `/sso/services`, `/sso/services/revoke`, `/steam/api-key`, `/steam/api-key/clear`, `/api/auth/mfa/{challenge,enroll,register,remove,verify}`, `/api/auth/api-keys*`, `/api/auth/passkeys/*`, `/api/client/account/ssh-keys*`, `/api/users/orders/create`.
