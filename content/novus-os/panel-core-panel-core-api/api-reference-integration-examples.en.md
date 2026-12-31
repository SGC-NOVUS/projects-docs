---
id: panel-core-integration-examples
cluster: novus-os
category: panel-core-panel-core-api
order: 40
status: active
version: 0.12.1-dev
title: API & OIDC Integration Examples
description: Practical curl and OAuth 2.0 / PKCE S256 integration examples using neutral
  placeholder domains.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/integration_examples.md
managed_by: sync_private_docs
---
# API & OIDC Integration Examples

Replace `panel.domain.com`, `id.domain.com`, and placeholder tokens with your own environment values.

## 1. Calling `novus-panel` with a Scoped API Key

Create an API key under **Profile → API Keys** (`POST /api/auth/api-keys`), then authenticate with a Bearer header:

```bash
curl -sfS \
  -H "Authorization: Bearer <API_KEY>" \
  -H "Accept: application/json" \
  "https://panel.domain.com/api/health"
```

```bash
# List accessible instances
curl -sfS \
  -H "Authorization: Bearer <API_KEY>" \
  "https://panel.domain.com/api/instances"
```

## 2. Discovering `novus-id` OIDC Metadata

```bash
curl -sfS "https://id.domain.com/.well-known/openid-configuration" | jq .
curl -sfS "https://id.domain.com/.well-known/jwks.json" | jq .
```

## 3. OAuth 2.0 Authorization Code + PKCE (`S256`)

1. Register an OAuth2 client either via the Account Portal (**OAuth Apps**, self-service up to 10 apps, `is_trusted=false`) or via CLI for trusted internal apps:
   ```bash
   novus-id client-register my-app https://app.domain.com/callback
   ```
2. Redirect the user to `https://id.domain.com/oauth/authorize` with `response_type=code`, `client_id`, `redirect_uri`, `scope=openid profile email`, `state`, `code_challenge`, and `code_challenge_method=S256`.
3. Exchange the code server-side at `POST https://id.domain.com/oauth/token` with `code_verifier`:

```bash
curl -sfS -X POST "https://id.domain.com/oauth/token" \
  -d "grant_type=authorization_code" \
  -d "client_id=my-app" \
  -d "client_secret=<CLIENT_SECRET>" \
  -d "code=<AUTH_CODE>" \
  -d "redirect_uri=https://app.domain.com/callback" \
  -d "code_verifier=<PKCE_VERIFIER>"
```

4. Verify the returned `id_token` (`RS256`) against `https://id.domain.com/.well-known/jwks.json` and call `GET https://id.domain.com/oauth/userinfo` if additional claims are needed.

## 4. Handling `423 step_up_required`

Sensitive endpoints may return HTTP `423` with error code `step_up_required`:

```json
{ "ok": false, "error": { "code": "step_up_required", "message": "Fresh MFA verification required" } }
```

Prompt the user for a TOTP code, complete step-up verification, and retry the original request once.

## 5. Opening a WebSocket PTY Session

```bash
# Step 1: mint a single-use ticket
TICKET="$(curl -sfS -X POST \
  -H "Authorization: Bearer <API_KEY>" \
  "https://panel.domain.com/api/instances/<NID>/pty-ticket" | jq -r '.data.ticket')"

# Step 2: connect via WebSocket (with Origin matching NOVUS_PTY_ALLOWED_ORIGINS)
# wss://panel.domain.com/ws/instances/<NID>/pty?ticket=${TICKET}
```
