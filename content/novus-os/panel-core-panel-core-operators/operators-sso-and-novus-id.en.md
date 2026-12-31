---
id: operator-runbook-sso
cluster: novus-os
category: panel-core-panel-core-operators
order: 20
status: active
version: 0.12.1-dev
title: Runbook — SSO, External OIDC & NOVUS•ID TLS
description: Day-1 runbook for configuring dynamic External OIDC with hot-reload,
  Own IdP split UI, enforce_panel_login, emergency ?local=1 access, and one-click
  NOVUS•ID TLS/Nginx provisioning.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/sso-and-novus-id.md
managed_by: sync_private_docs
---
# Runbook: SSO, External OIDC & NOVUS•ID TLS

- **Prerequisites:** Valid DNS `A` records for `panel.domain.com` and `id.domain.com`; working `global_admin` / `system_admin` session.
- **Risk:** High — misconfiguring `enforce_panel_login` can block standard browser login (keep `?local=1` emergency procedure ready).

## 1. Own IdP vs External OIDC (`628aa8d`)

Open **Administration → Settings → Authentication (SSO)**:

- **Own IdP (`novus-id`):** Manages accounts directly on `https://id.domain.com`. Use **One-Click TLS/Nginx Provisioning** (`2674232`) to automate Nginx reverse proxy and TLS certificate setup for the IdP domain via the paired local agent.
- **External OIDC (`sso_external`):** Stored dynamically in PostgreSQL `panel_settings` and **hot-reloaded** without restarting `novus-panel`. Supply:
  - Issuer URL (e.g., `https://sso.domain.com`)
  - Client ID and Client Secret
  - Redirect URI: `https://panel.domain.com/api/auth/sso/callback`
  - Click **Probe** (`POST /api/novusid/admin/external/probe`) to validate discovery metadata before enabling.

**`novus-id` Token Lifetimes & Protocols:** Auth code **`2m`**, Access token **`5m`**, Refresh token **`24h`**, `RS256` + `PKCE S256`, scopes `openid`, `profile`, `email`, `account.manage`, grants `authorization_code`, `refresh_token`, `client_credentials`. Override `NOVUS_ID_PUBLIC_SITE` in `/etc/novus/secrets/novus-id.env` to control where `GET /` redirects.

**Supported Social Providers:** `telegram`, `steam`, `google`, `discord`, `github`, `microsoft`, `gitlab`, `apple`, `custom_oidc`. Canonical callback: `https://id.domain.com/auth/social/callback`.

## 2. Enforcing SSO Login (`enforce_panel_login`, `a8d7e8e`)

1. Test SSO login completely in an incognito browser **before** enabling enforcement.
2. Toggle **`enforce_panel_login`** in Settings (or set `NOVUS_SSO_ONLY=true` in `novus-panel.env` if env-level lockdown is preferred).
3. Verify unauthenticated visitors to `https://panel.domain.com/` redirect to the IdP and land back inside the panel.

## 3. Verification

```bash
curl -sfS "https://id.domain.com/.well-known/openid-configuration" | jq '{issuer, authorization_endpoint, token_endpoint, jwks_uri}'
```

Confirm Nginx rate limits (`12r/m` auth, `120r/m` `/oauth/token`) and `access_log off` on SSO callbacks are active.

## 4. Rollback / Break-Glass Recovery

1. Open `https://panel.domain.com/login?local=1`.
2. Sign in with a local administrator account (Passkey or password).
3. Disable `enforce_panel_login` or correct the `sso_external` issuer/client fields in Settings.
4. If `NOVUS_SSO_ONLY=true` was set in `novus-panel.env`, set it to `false` and run `systemctl restart novus-panel`.
