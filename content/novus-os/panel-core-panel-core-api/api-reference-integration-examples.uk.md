---
id: panel-core-integration-examples
cluster: novus-os
category: panel-core-panel-core-api
order: 40
status: active
version: 0.12.1-dev
title: Приклади інтеграції API та OIDC
description: Практичні приклади інтеграції з curl і OAuth 2.0 / PKCE S256 із використанням нейтральних демонстраційних доменів.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/integration_examples.md
managed_by: sync_private_docs
---
# Приклади інтеграції API та OIDC

Замініть `panel.domain.com`, `id.domain.com` і демонстраційні токени значеннями вашого середовища.

## 1. Виклик `novus-panel` з обмеженим API-ключем

Створіть API-ключ у розділі **Profile → API Keys** (`POST /api/auth/api-keys`), а потім автентифікуйтеся за допомогою заголовка Bearer:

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

## 2. Отримання метаданих OIDC `novus-id`

```bash
curl -sfS "https://id.domain.com/.well-known/openid-configuration" | jq .
curl -sfS "https://id.domain.com/.well-known/jwks.json" | jq .
```

## 3. OAuth 2.0 Authorization Code + PKCE (`S256`)

1. Зареєструйте клієнта OAuth2 через портал облікового запису (**OAuth Apps**, самообслуговування до 10 застосунків, `is_trusted=false`) або через CLI для довірених внутрішніх застосунків:
   ```bash
   novus-id client-register my-app https://app.domain.com/callback
   ```
2. Переспрямуйте користувача на `https://id.domain.com/oauth/authorize` із параметрами `response_type=code`, `client_id`, `redirect_uri`, `scope=openid profile email`, `state`, `code_challenge` та `code_challenge_method=S256`.
3. Обміняйте код на стороні сервера за допомогою запиту `POST https://id.domain.com/oauth/token` і параметра `code_verifier`:

```bash
curl -sfS -X POST "https://id.domain.com/oauth/token" \
  -d "grant_type=authorization_code" \
  -d "client_id=my-app" \
  -d "client_secret=<CLIENT_SECRET>" \
  -d "code=<AUTH_CODE>" \
  -d "redirect_uri=https://app.domain.com/callback" \
  -d "code_verifier=<PKCE_VERIFIER>"
```

4. Перевірте повернений `id_token` (`RS256`) за `https://id.domain.com/.well-known/jwks.json` і викличте `GET https://id.domain.com/oauth/userinfo`, якщо потрібні додаткові твердження (claims).

## 4. Обробка `423 step_up_required`

Захищені ендпоінти можуть повертати HTTP `423` із кодом помилки `step_up_required`:

```json
{ "ok": false, "error": { "code": "step_up_required", "message": "Fresh MFA verification required" } }
```

Запитайте в користувача код TOTP, завершіть підвищену автентифікацію (step-up) і одноразово повторіть початковий запит.

## 5. Відкриття WebSocket-сесії PTY

```bash
# Step 1: mint a single-use ticket
TICKET="$(curl -sfS -X POST \
  -H "Authorization: Bearer <API_KEY>" \
  "https://panel.domain.com/api/instances/<NID>/pty-ticket" | jq -r '.data.ticket')"

# Step 2: connect via WebSocket (with Origin matching NOVUS_PTY_ALLOWED_ORIGINS)
# wss://panel.domain.com/ws/instances/<NID>/pty?ticket=${TICKET}
```
