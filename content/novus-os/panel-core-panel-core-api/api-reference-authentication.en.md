---
id: panel-core-api-authentication
cluster: novus-os
category: panel-core-panel-core-api
order: 10
status: active
version: 0.12.1-dev
title: Authentication, SSO, MFA & OAuth2 Reference
description: Complete Go authentication architecture for novus-panel and standalone
  novus-id, covering sessions, API keys, Passkeys, TOTP, dynamic External OIDC, step-up
  423, and self-service OAuth2 apps.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/authentication.md
managed_by: sync_private_docs
---
# Authentication, SSO, MFA & OAuth2 Reference

Both **`novus-panel`** (`security`, `iam`, `novusidadmin`) and standalone **`novus-id`** implement full Go-native authentication. Legacy PHP cookies (`sgc_sso`) are retired.

## 1. Supported Authentication Mechanisms

| Mechanism | Endpoints (`novus-panel`) | Notes |
| --- | --- | --- |
| **Browser session cookie** | `POST /api/auth/login`, `POST /api/auth/panel/login` | Sets `__Host-novus-session` (`HttpOnly`, `Secure`). Dummy-hash timing guard mitigates user enumeration. |
| **Bearer API key** | `/api/auth/api-keys*`, `/api/client/account` | Scoped programmatic access for automation and client integrations. |
| **TOTP 2FA** | `/api/auth/panel/totp/verify`, enroll/register/challenge/verify/remove | Authenticator app 2FA with one-time recovery codes. |
| **WebAuthn Passkeys** | `/api/auth/passkeys/{register,verify,login,list,revoke}` | FIDO2 / Passkeys via `go-webauthn/webauthn`. **Mandatory** before authenticating as `system_admin`. |
| **Social auth** | `providers`, `redirect`, `callback`, `unlink` | Linked external identity providers with unlink protection. |
| **OIDC SSO (Own or External IdP)** | `/api/auth/sso/{start,callback,mfa}` | Authorization Code + **PKCE S256**. Configured via env vars (`NOVUS_SSO_*`) or dynamically in `panel_settings` (`sso_external`, hot-reloaded without restart). |

## 2. Enforced SSO & Emergency Local Access

- **DB-backed redirect (`enforce_panel_login`, commit `a8d7e8e`):** When enabled in **Settings → Authentication (External SSO)** — or when `NOVUS_SSO_ONLY` is active — unauthenticated browser requests redirect directly to the SSO flow.
- **Emergency local login:** Append **`?local=1`** to `https://panel.domain.com/login?local=1` to bypass automatic SSO redirection and sign in with local credentials / Passkey if an external IdP is unreachable.

## 3. Authorization, RBAC & Step-Up (`423 step_up_required`)

- **Middleware:** `identityRouteBoundary` evaluates `identityRoutePolicies`, `identityDomainPolicies`, optional license checks (`NOVUS_LICENSE_ENFORCEMENT`), and dynamic OIM policy groups (including conditional IP allowlisting).
- **HTTP status contract:**
  - `401 Unauthorized` — missing, expired, or invalid session/API key.
  - `403 Forbidden` — authenticated identity lacks the required permission/scope.
  - `423 Locked` (`step_up_required`) — sensitive action requires a fresh TOTP/MFA step-up verification before retrying.

## 4. Standalone `novus-id` OIDC Provider (`https://id.domain.com`)

`novus-id` exposes **80 routes** using **RS256** signing keys (`/etc/novus/id-go/active.pem`) and **PKCE S256** (auth code **`2m`**, access token **`5m`**, refresh token **`24h`**, scopes `openid`, `profile`, `email`, `account.manage`, grants `authorization_code`, `refresh_token`, `client_credentials`):

| Group | Endpoints |
| --- | --- |
| **Discovery & Keys** | `GET /.well-known/openid-configuration`, `GET /.well-known/jwks.json` (supports retired keys via `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS`) |
| **OAuth 2.0 / OIDC** | `/oauth/authorize`, `/oauth/token`, `/oauth/revoke`, `/oauth/userinfo`, `/oauth/logout` |
| **Hosted Auth UI** | `/login`, `/register` (gated by `NOVUS_ID_REGISTRATION_ENABLED`), `/auth/{ui,gateway,login,social/providers,login/{provider},passkey/*,complete-profile/*,recovery/*}` |
| **Account Portal** | `/account`, `/account/{password,sessions/revoke,applications/revoke,totp,totp/disable,passkeys/enroll}`, `/assets/clients/{client_id}/logo` |
| **Self-Service API** | `/api/v1/account/*` (profile, sessions, 2FA, Passkeys, connected apps, **`/api/v1/account/oauth-apps*`**) |
| **Health** | `/health` (loopback only; blocked externally with `404` by Nginx) |

### Self-Service Owned OAuth2 Applications (Migration `0082`)

End users can register and manage their own OAuth2 applications through `/api/v1/account/oauth-apps*` (and the account portal UI):

- Executed via four `SECURITY DEFINER` PostgreSQL functions (`0082_novus_id_oauth_clients_owner_pg18.sql`), keeping the `novus_id` DB role **SELECT-only** on `oauth_clients`.
- Enforces `owner_user_id` ownership, forces **`is_trusted = false`** (always shows consent screen), caps each user at **10** owned applications (`oauth_app_limit_reached`), generates `nid_app_` + 24 hex IDs and `nsec_` + 48 hex secrets (bcrypt cost 10, shown once), enforces `confidential` + `["authorization_code","refresh_token"]` + `["openid","profile","email"]`, and validates up to **8 HTTPS-only** redirect URIs (max `512` chars, no userinfo/`#fragment`).
- Supports redirect URI normalization, secret rotation, and optional client logo upload.
