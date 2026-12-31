---
id: panel-core-api-authentication
cluster: novus-os
category: panel-core-panel-core-api
order: 10
status: active
version: 0.12.1-dev
title: 'Довідник з автентифікації, SSO, MFA та OAuth2'
description: 'Повна Go-архітектура автентифікації для novus-panel та автономного novus-id: сесії, ключі API, Passkeys, TOTP, динамічний зовнішній OIDC, step-up 423 і застосунки OAuth2 самообслуговування.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/authentication.md
managed_by: sync_private_docs
---
# Довідник з автентифікації, SSO, MFA та OAuth2

І **`novus-panel`** (`security`, `iam`, `novusidadmin`), і автономний **`novus-id`** реалізують повністю нативну автентифікацію на Go. Застарілі PHP-cookie (`sgc_sso`) виведено з експлуатації.

## 1. Підтримувані механізми автентифікації

| Механізм | Ендпоїнти (`novus-panel`) | Примітки |
| --- | --- | --- |
| **Cookie браузерної сесії** | `POST /api/auth/login`, `POST /api/auth/panel/login` | Встановлює `__Host-novus-session` (`HttpOnly`, `Secure`). Захист за часом із фіктивним гешем (dummy-hash) зменшує ризик перебору користувачів. |
| **Bearer-ключ API** | `/api/auth/api-keys*`, `/api/client/account` | Програмний доступ з обмеженими областями для автоматизації та клієнтських інтеграцій. |
| **TOTP 2FA** | `/api/auth/panel/totp/verify`, enroll/register/challenge/verify/remove | Двофакторна автентифікація через застосунок-автентифікатор з одноразовими кодами відновлення. |
| **WebAuthn Passkeys** | `/api/auth/passkeys/{register,verify,login,list,revoke}` | FIDO2 / Passkeys на базі `go-webauthn/webauthn`. **Обов'язкові** перед автентифікацією як `system_admin`. |
| **Соціальна автентифікація** | `providers`, `redirect`, `callback`, `unlink` | Прив'язані зовнішні провайдери ідентифікації із захистом від відв'язування. |
| **OIDC SSO (власний або зовнішній IdP)** | `/api/auth/sso/{start,callback,mfa}` | Authorization Code + **PKCE S256**. Налаштовується через змінні середовища (`NOVUS_SSO_*`) або динамічно в `panel_settings` (`sso_external`, гаряче перезавантаження без перезапуску). |

## 2. Примусовий SSO та аварійний локальний вхід

- **Переспрямування на основі БД (`enforce_panel_login`, коміт `a8d7e8e`):** коли опцію увімкнено в розділі **Налаштування → Автентифікація (Зовнішній SSO)** — або коли активна змінна `NOVUS_SSO_ONLY` — неавтентифіковані запити браузера переспрямовуються безпосередньо на сценарій SSO.
- **Аварійний локальний вхід:** додайте **`?local=1`** до адреси `https://panel.domain.com/login?local=1`, щоб обійти автоматичне переспрямування SSO й увійти за локальними обліковими даними / Passkey, якщо зовнішній IdP недоступний.

## 3. Авторизація, RBAC і Step-Up (`423 step_up_required`)

- **Middleware:** `identityRouteBoundary` обчислює `identityRoutePolicies`, `identityDomainPolicies`, необов'язкові перевірки ліцензії (`NOVUS_LICENSE_ENFORCEMENT`) і динамічні групи політик OIM (включно з умовними білими списками IP).
- **Контракт кодів стану HTTP:**
  - `401 Unauthorized` — відсутні, прострочені або недійсні сесія чи ключ API.
  - `403 Forbidden` — автентифікований обліковий запис не має потрібного дозволу або області дії.
  - `423 Locked` (`step_up_required`) — чутлива дія вимагає свіжого підтвердження TOTP/MFA (step-up) перед повторною спробою.

## 4. Автономний OIDC-провайдер `novus-id` (`https://id.domain.com`)

`novus-id` надає **80 маршрутів** із ключами підпису **RS256** (`/etc/novus/id-go/active.pem`) і **PKCE S256** (код авторизації **`2m`**, токен доступу **`5m`**, токен оновлення **`24h`**, області `openid`, `profile`, `email`, `account.manage`, типи грантів `authorization_code`, `refresh_token`, `client_credentials`):

| Група | Ендпоїнти |
| --- | --- |
| **Виявлення та ключі** | `GET /.well-known/openid-configuration`, `GET /.well-known/jwks.json` (підтримує виведені з обігу ключі через `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS`) |
| **OAuth 2.0 / OIDC** | `/oauth/authorize`, `/oauth/token`, `/oauth/revoke`, `/oauth/userinfo`, `/oauth/logout` |
| **Розміщений UI автентифікації** | `/login`, `/register` (керується `NOVUS_ID_REGISTRATION_ENABLED`), `/auth/{ui,gateway,login,social/providers,login/{provider},passkey/*,complete-profile/*,recovery/*}` |
| **Портал акаунта** | `/account`, `/account/{password,sessions/revoke,applications/revoke,totp,totp/disable,passkeys/enroll}`, `/assets/clients/{client_id}/logo` |
| **API самообслуговування** | `/api/v1/account/*` (профіль, сесії, 2FA, Passkeys, підключені застосунки, **`/api/v1/account/oauth-apps*`**) |
| **Стан (Health)** | `/health` (лише loopback; ззовні блокується Nginx із кодом `404`) |

### Власні застосунки OAuth2 у режимі самообслуговування (міграція `0082`)

Кінцеві користувачі можуть реєструвати власні застосунки OAuth2 та керувати ними через `/api/v1/account/oauth-apps*` (і UI порталу акаунта):

- Виконується через чотири функції PostgreSQL із `SECURITY DEFINER` (`0082_novus_id_oauth_clients_owner_pg18.sql`), що зберігає для ролі БД `novus_id` доступ **лише на `SELECT`** до таблиці `oauth_clients`.
- Перевіряє володіння через `owner_user_id`, примусово встановлює **`is_trusted = false`** (завжди відображається екран згоди), обмежує кожного користувача **10** власними застосунками (`oauth_app_limit_reached`), генерує ідентифікатори `nid_app_` + 24 hex-символи та секрети `nsec_` + 48 hex-символів (bcrypt cost 10, показується один раз), примусово задає `confidential` + `["authorization_code","refresh_token"]` + `["openid","profile","email"]` і валідує до **8 redirect URI лише по HTTPS** (макс. `512` символів, без userinfo/`#fragment`).
- Підтримує нормалізацію redirect URI, ротацію секрету та необов'язкове завантаження логотипа клієнта.
