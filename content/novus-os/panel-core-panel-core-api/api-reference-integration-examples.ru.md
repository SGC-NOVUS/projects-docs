---
id: panel-core-integration-examples
cluster: novus-os
category: panel-core-panel-core-api
order: 40
status: active
version: 0.12.1-dev
title: Примеры интеграции API и OIDC
description: Практические примеры интеграции с curl и OAuth 2.0 / PKCE S256 с использованием нейтральных демонстрационных доменов.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/integration_examples.md
managed_by: sync_private_docs
---
# Примеры интеграции API и OIDC

Замените `panel.domain.com`, `id.domain.com` и демонстрационные токены значениями вашей среды.

## 1. Вызов `novus-panel` с ограниченным API-ключом

Создайте API-ключ в разделе **Profile → API Keys** (`POST /api/auth/api-keys`), затем аутентифицируйтесь с помощью заголовка Bearer:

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

## 2. Получение метаданных OIDC `novus-id`

```bash
curl -sfS "https://id.domain.com/.well-known/openid-configuration" | jq .
curl -sfS "https://id.domain.com/.well-known/jwks.json" | jq .
```

## 3. OAuth 2.0 Authorization Code + PKCE (`S256`)

1. Зарегистрируйте клиента OAuth2 либо через портал учётной записи (**OAuth Apps**, самообслуживание до 10 приложений, `is_trusted=false`), либо через CLI для доверенных внутренних приложений:
   ```bash
   novus-id client-register my-app https://app.domain.com/callback
   ```
2. Перенаправьте пользователя на `https://id.domain.com/oauth/authorize` с параметрами `response_type=code`, `client_id`, `redirect_uri`, `scope=openid profile email`, `state`, `code_challenge` и `code_challenge_method=S256`.
3. Обменяйте код на стороне сервера с помощью запроса `POST https://id.domain.com/oauth/token` и параметра `code_verifier`:

```bash
curl -sfS -X POST "https://id.domain.com/oauth/token" \
  -d "grant_type=authorization_code" \
  -d "client_id=my-app" \
  -d "client_secret=<CLIENT_SECRET>" \
  -d "code=<AUTH_CODE>" \
  -d "redirect_uri=https://app.domain.com/callback" \
  -d "code_verifier=<PKCE_VERIFIER>"
```

4. Проверьте возвращённый `id_token` (`RS256`) по `https://id.domain.com/.well-known/jwks.json` и вызовите `GET https://id.domain.com/oauth/userinfo`, если требуются дополнительные утверждения (claims).

## 4. Обработка `423 step_up_required`

Защищённые эндпоинты могут возвращать HTTP `423` с кодом ошибки `step_up_required`:

```json
{ "ok": false, "error": { "code": "step_up_required", "message": "Fresh MFA verification required" } }
```

Запросите у пользователя код TOTP, завершите повышенную аутентификацию (step-up) и однократно повторите исходный запрос.

## 5. Открытие WebSocket-сессии PTY

```bash
# Step 1: mint a single-use ticket
TICKET="$(curl -sfS -X POST \
  -H "Authorization: Bearer <API_KEY>" \
  "https://panel.domain.com/api/instances/<NID>/pty-ticket" | jq -r '.data.ticket')"

# Step 2: connect via WebSocket (with Origin matching NOVUS_PTY_ALLOWED_ORIGINS)
# wss://panel.domain.com/ws/instances/<NID>/pty?ticket=${TICKET}
```
