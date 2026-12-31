---
id: module-novus-id-manual
cluster: novus-os
category: modules-modules-novus-id
order: 40
status: active-standalone
version: 1.1.0
title: "NOVUS•ID SSO та провайдер OIDC — посібник користувача й оператора"
description: "Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля novus-id."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/manual.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO та провайдер OIDC — посібник користувача й оператора

> **Статус:** Активний (автономний бінарний файл Go `novus-id` + `novusidadmin`) · **ID модуля:** `novus-id` · **Версія:** `1.1.0`

## 1. Огляд

Автономний провайдер ідентифікації OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), що підписує JWT-токени алгоритмом RS256 із PKCE S256, підтримкою WebAuthn Passkeys, TOTP 2FA, прив'язкою соціальних облікових записів, порталом самообслуговування (Account Portal) і користувацькими застосунками OAuth2 (`0082`, щонайбільше 10 застосунків, `is_trusted=false`).

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.settings.manage` (для `/api/novusid/admin/*` і `/api/sso/*`)
- Область дії (scope) `account.manage` (для Bearer-токенів `/api/v1/account/*`)

> **Примітка щодо ініціалізації ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `auth:login`
- `auth:users:read`
- `auth:sessions:write`

Чутливі операції змін можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжої перевірки TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес

1. **Кінцеві користувачі — захист облікового запису:** Увійдіть на `https://id.domain.com/account`, підключіть TOTP та збережіть коди відновлення офлайн, а також зареєструйте щонайменше два ключі доступу WebAuthn Passkeys.
2. **Розробники — створення власного застосунку OAuth2 (`0082`):** Відкрийте **Account Portal -> OAuth Apps**, укажіть назву застосунку та HTTPS Redirect URI, за потреби завантажте логотип, скопіюйте Client ID і Secret (відображаються один раз) та налаштуйте потік Authorization Code + PKCE `S256` відносно `/.well-known/openid-configuration`.
3. **Адміністратори — керування довіреними клієнтами:** Використовуйте в панелі **Administration -> Settings -> Authentication** або CLI `novus-id client-register <id> <redirect-uri>` / `client-rotate <id> <redirect-uri>`.
4. **Адміністратори — ротація ключів підпису RSA:** Опублікуйте відкритий ключ, що виводиться з використання, у `NOVUS_ID_RETIRED_JWKS_FILE`, замініть `active.pem`, перезапустіть `novus-id`, переконайтеся, що обидва ключі присутні в `/.well-known/jwks.json`, а потім видаліть старий ключ після завершення максимального TTL токена.

## 4. Змінні середовища та параметри виконання

- `NOVUS_ID_HTTP_ADDR` (обов'язковий loopback `127.0.0.1:18086`)
- `NOVUS_ID_POSTGRES_DSN` (`novus_id`)
- `NOVUS_ID_ISSUER`
- `NOVUS_ID_SIGNER_FILE`
- `NOVUS_ID_PASSKEY_ORIGIN`
- `NOVUS_ID_REGISTRATION_ENABLED`
- `NOVUS_ID_RETIRED_JWKS_FILE`
- `NOVUS_ID_RETIRED_PUBLIC_KEYS`

## 5. Активні кінцеві точки Control-Plane (71 шлях)

Повні схеми запитів/відповідей та визначення компонентів див. у [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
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
| `GET`, `POST` | `/api/novusid/admin/external` | Читання динамічної конфігурації зовнішнього OIDC SSO з panel_settings |
| `POST` | `/api/novusid/admin/external/probe` | Перевірка кінцевої точки виявлення (discovery) зовнішнього видавця OIDC |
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
| `GET` | `/api/v1/account/applications` | Список підключених застосунків OAuth |
| `POST` | `/api/v1/account/applications/revoke` | Відкликання дозволу застосунку OAuth та його токенів |
| `GET` | `/api/v1/account/audit` | Список останніх подій аудиту безпеки облікового запису з IP та зведенням про пристрій |
| `GET` | `/api/v1/account/identities` | Список прив'язаних соціальних профілів і доступних провайдерів |
| `POST` | `/api/v1/account/identities/link/{provider}` | Початок прив'язки провайдера соціальної автентифікації до автентифікованого облікового запису |
| `POST` | `/api/v1/account/identities/unlink` | Відв'язування провайдера соціальної автентифікації (блокує видалення останнього способу входу) |
| `DELETE` | `/api/v1/account/identities/{provider}` | Відв'язування провайдера соціальної автентифікації (блокує видалення останнього способу входу) |
| `GET`, `POST` | `/api/v1/account/oauth-apps` | Список користувацьких застосунків OAuth2, створених поточним користувачем |
| `POST` | `/api/v1/account/oauth-apps/delete` | Видалення користувацького застосунку OAuth2 |
| `POST` | `/api/v1/account/oauth-apps/rotate-secret` | Ротація секрету клієнта для користувацького застосунку OAuth2 |
| `POST` | `/api/v1/account/oauth-apps/update` | Оновлення Redirect URI або метаданих для користувацького застосунку OAuth2 |
| `GET` | `/api/v1/account/overview` | Повний огляд облікового запису NOVUS-ID (профіль, прив'язані провайдери, ключі доступу, сеанси, застосунки, аудит) |
| `GET` | `/api/v1/account/passkeys` | Список активних ключів доступу WebAuthn для облікового запису |
| `POST` | `/api/v1/account/passkeys/delete` | Відкликання ключа доступу (блокує видалення останнього способу входу) |
| `POST` | `/api/v1/account/passkeys/register/finish` | Завершення реєстрації ключа доступу WebAuthn |
| `POST` | `/api/v1/account/passkeys/register/options` | Початок реєстрації ключа доступу WebAuthn |
| `DELETE` | `/api/v1/account/passkeys/{credential_id}` | Відкликання ключа доступу (блокує видалення останнього способу входу) |
| `POST` | `/api/v1/account/password` | Зміна пароля облікового запису з додатковою перевіркою MFA (step-up) |
| `GET`, `PATCH`, `POST` | `/api/v1/account/profile` | Читання профілю облікового запису NOVUS-ID |
| `GET` | `/api/v1/account/sessions` | Список активних сеансів облікового запису з реальною IP-адресою та розібраними метаданими пристрою |
| `POST` | `/api/v1/account/sessions/revoke` | Відкликання конкретного сеансу |
| `POST` | `/api/v1/account/sessions/revoke-others` | Відкликання всіх сеансів, окрім поточного |
| `POST` | `/api/v1/account/totp/confirm` | Підтвердження підключення TOTP і випуск 10 одноразових кодів відновлення |
| `POST` | `/api/v1/account/totp/disable` | Вимкнення TOTP та очищення кодів відновлення з перевіркою step-up |
| `POST` | `/api/v1/account/totp/recovery-codes/regenerate` | Повторне генерування 10 одноразових кодів відновлення з перевіркою step-up |
| `POST` | `/api/v1/account/totp/reset` | Атомарне скидання секрету TOTP і перевипуск кодів відновлення |
| `GET`, `POST` | `/api/v1/account/totp/setup` | Ініціалізація секрету підключення TOTP та запиту перевірки |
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

## 6. Усунення несправностей

| Симптом / Помилка | Рішення |
| --- | --- |
| `oauth_app_limit_reached` | Користувач уже володіє максимальною кількістю застосунків OAuth2 (**10**), визначеною міграцією `0082`. Спочатку видаліть невикористовуваний застосунок. |
| `identity_mfa_unavailable` | Вхід із роллю `system_admin` потребує попередньо зареєстрованого ключа доступу WebAuthn Passkey (`novus-panel bootstrap-passkey <NID>`). |
| Зовнішній запит `GET https://id.domain.com/health` повертає 404 | Очікуваний захід безпеки — натомість опитуйте `http://127.0.0.1:18086/health` локально через SSH. |
| Втрачено пароль адміністратора | Виконайте `novus-id recover-panel-password NID-0000000` на хості з локальним Unix-сокетом `/var/run/postgresql:5432`. |

## 7. Відомі обмеження та застереження

- В архіві релізу `releases/novus-id/1.1.0/` відсутній `.sig.json`; у `registry/index.json` досі зазначено версію `1.0.0`.
- Вкладений застарілий маніфест `src/Backend/Modules/NovusId/module.json` досі оголошує `version: 0.1.0` (`beta`).
- Між каталогами `src/Backend/Modules/NovusId/Resources/js/` та `src/Frontend/NovusId/` наявні дубльовані компоненти Vue.
- Назви дозволів у `module.json` використовують синтаксис із двокрапкою (`auth:login`, `auth:users:read`, `auth:sessions:write`) замість `platform.*`.

## 8. Пов'язані посібники

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
- `panel-core/docs/manual/system/novus_id.md`
