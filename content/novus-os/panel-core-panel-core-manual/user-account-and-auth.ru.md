---
id: user-account-and-auth
cluster: novus-os
category: panel-core-panel-core-manual
order: 20
status: active
version: 0.12.1-dev
title: Учетная запись, NOVUS•ID и аутентификация
description: "Исчерпывающее руководство по /login, срокам действия и маршрутам автономного novus-id OIDC, порталу учетной записи, TOTP/Passkeys, привязке соцсетей, собственным OAuth2-приложениям (0082), профилю панели /profile (все 5 вкладок), API-ключам и SSH-ключам."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/account-and-auth.md
managed_by: sync_private_docs
---
# Учетная запись, NOVUS•ID и аутентификация

Каждый пользователь NOVUS-OS имеет неизменяемый внутренний идентификатор **UUIDv7** (`nid_id`) и человекочитаемый монотонный публичный идентификатор **`NID-`** (например, **`NID-0000000`**, который всегда резервируется `novus-installer` `v0.2.4-dev+` для начальной учетной записи `global_admin`).

Аутентификация охватывает две поверхности:
1. **Вход в панель и профиль** (`https://panel.domain.com/login` и `/profile`, обслуживаются `novus-panel`).
2. **Автономный OIDC-провайдер и портал учетной записи NOVUS•ID** (`https://id.domain.com`, loopback `127.0.0.1:18086`, обслуживается `novus-id`).

---

## 1. Вход в панель (`https://panel.domain.com/login`, `GoLogin.vue`)

Go-сервер внедряет флаги возможностей в `/login` (`data-passkeys="enabled"`, `data-sso="enabled"`, `data-sso-only="enabled"` при принудительном режиме) и применяет тему без мерцания (`localStorage['sgc.mode']`: `light` / `dark` / `system`) плюс переключатель языка (`en` / `ru` / `uk`).

### Доступные сценарии входа

| Режим | Поля формы и клиентская валидация | Эндпоинт(ы) |
| --- | --- | --- |
| **Пароль (+ условный TOTP)** | `login` (`required`, `maxlength=191`), `password` (`required`); если активна 2FA: `totp` (`inputmode="numeric"`, `pattern="[0-9]{6}"`, `maxlength=6`, `required`) | `POST /api/auth/login` |
| **WebAuthn Passkey** | Использует браузерный `PublicKeyCredential.parseRequestOptionsFromJSON`. Обязательно для учетных записей с ролью **`system_admin`** (иначе `identity_mfa_unavailable`). | `POST /api/auth/passkeys/login/options`, `POST /api/auth/passkeys/login` |
| **Перенаправление SSO** | Перенаправляет на `novus-id` или настроенного внешнего OIDC-провайдера с использованием Authorization Code + PKCE `S256` | `GET /api/auth/sso/start` → `GET /api/auth/sso/callback` |
| **Шаг MFA для SSO (`?step=mfa`)** | Завершает проверку TOTP после обратного вызова внешнего SSO | `POST /api/auth/sso/mfa` |
| **Проверка сессии** | Загружает профиль аутентифицированной учетной записи при инициализации страницы | `GET /api/auth/me` |

### Принудительный SSO и аварийный обход (`?local=1`)
Когда включен `enforce_panel_login` (`panel_settings`, перезагружается без перезапуска) или `NOVUS_SSO_ONLY=true`, переход на `/login` автоматически перенаправляет на `/api/auth/sso/start`, **если только** не указан один из следующих параметров запроса:
- **`?local=1`** — аварийный обход для локального входа (сохраните этот URL в командном ранбуке!)
- **`?sso=failed`** — отображает форму входа с сообщением об ошибке вместо зацикливания
- **`?step=mfa`** — отображает шаг проверки SSO MFA

---

## 2. Автономный OIDC-провайдер NOVUS•ID (`https://id.domain.com`)

### Параметры протокола (`internal/domains/novusid/protocol.go`)

| Параметр | Значение |
| --- | --- |
| **Алгоритм подписи** | `RS256` (приватный ключ `/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) |
| **Метод PKCE** | `S256` |
| **Срок жизни кода авторизации** | **`2 минуты`** |
| **Срок жизни токена доступа (access token)** | **`5 минут`** |
| **Срок жизни токена обновления (refresh token)** | **`24 часа`** |
| **Поддерживаемые области (scopes)** | `openid`, `profile`, `email`, `account.manage` |
| **Поддерживаемые типы грантов** | `authorization_code`, `refresh_token`, `client_credentials` |
| **Методы аутентификации эндпоинта токенов** | `client_secret_basic`, `client_secret_post`, `none` |
| **Предустановленные доверенные системные клиенты (`0002`)** | `novus-panel` (`public`, redirect `["/api/auth/sso/callback"]`, scopes `openid profile email roles`), `novus-life` (`confidential`, разрешает `client_credentials`) |
| **Внешний доступ к `/health`** | Заблокирован Nginx (`404`); опрашивайте `http://127.0.0.1:18086/health` локально |

### Маршруты OIDC и встроенного веб-интерфейса

| Поверхность | Маршрут(ы) | Примечания |
| --- | --- | --- |
| **Discovery и JWKS** | `GET /.well-known/openid-configuration`, `GET /.well-known/jwks.json` | Включает выведенные из оборота ключи из `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS` во время ротации |
| **Эндпоинты OAuth 2.0** | `GET|POST /oauth/authorize`, `GET|POST /oauth/consent`, `POST /oauth/token`, `POST /oauth/revoke`, `GET|POST /oauth/userinfo`, `GET|POST /oauth/logout` | Ошибки протокола возвращаются в формате `{"error": "<code>"}` |
| **Вход и шлюз** | `GET|POST /login`, `GET /auth/ui`, `POST /auth/login`, `POST /auth/passkey/{options,login}`, `GET /auth/gateway` | Корневой `GET /` перенаправляет на `NOVUS_ID_PUBLIC_SITE` |
| **Самостоятельная регистрация** | `GET|POST /register` | Подключается **только** при `NOVUS_ID_REGISTRATION_ENABLED=true` |
| **Завершение профиля** | `GET|POST /auth/complete-profile`, `POST /auth/complete-profile/{send-otp,verify-otp}` | Используется после входа через соцсети, если email/профиль не заполнен |
| **Восстановление пароля** | `GET|POST /auth/recovery`, `POST /auth/recovery/{send-otp,reset}` | Требует настроенного почтового шлюза; резервная CLI-команда: `novus-id recover-panel-password <NID>` |
| **Авторизация через соцсети** | `GET /auth/social/providers`, `GET /auth/login/{provider}`, `GET /auth/social/link/{provider}`, `GET /auth/social/redirect`, `GET /auth/social/callback` | Поддерживаемые провайдеры: `telegram`, `steam`, `google`, `discord`, `github`, `microsoft`, `gitlab`, `apple`, `custom_oidc` |
| **Страницы портала учетной записи** | `GET /account`, `POST /account/password`, `POST /account/sessions/revoke`, `POST /account/applications/revoke`, `GET|POST /account/totp`, `POST /account/totp/disable`, `GET /account/passkeys/enroll` | Требует активной cookie `__Host-novus_id_session` |
| **Ресурсы (Assets)** | `GET /assets/clients/{client_id}/logo`, `GET /assets/novus-id-mark.png`, `GET /favicon.ico` | Логотипы клиентов хранятся в `oauth_clients.logo_data` (`0076`) |

---

## 3. JSON API самообслуживания портала учетной записи (`/api/v1/account/*`)

Аутентификация выполняется либо с помощью Bearer-токена с областью **`account.manage`**, либо через cookie `__Host-novus_id_session`. **Запросы, изменяющие состояние, строго требуют совпадения заголовка `Origin` с `NOVUS_ID_ISSUER`.** Ответы возвращаются в формате `{"ok": true, "data": ...}` или `{"ok": false, "error": {"code": ..., "message": ...}}`.

| Функция | Эндпоинт(ы) | Точные правила и валидация |
| --- | --- | --- |
| **Обзор** | `GET /api/v1/account/overview` | Возвращает `profile`, `identities`, `available_providers`, `passkeys`, `sessions`, `applications` и `audit` |
| **Профиль** | `GET|PATCH|POST /api/v1/account/profile` | `display_name` (`<= 191`), `avatar_url` (`http`/`https`, `<= 1024`), `language_pref` (`en` \| `ru` \| `uk`), `email` (переключение только между подтвержденными каноническими псевдонимами) |
| **Пароль** | `POST /api/v1/account/password` | Длина **`12–72` байта**; требуется **повышенная проверка (step-up) по `totp` или `recovery_code`** |
| **TOTP и коды восстановления** | `GET|POST /api/v1/account/totp/setup`, `POST /api/v1/account/totp/{confirm,reset,disable}`, `POST /api/v1/account/totp/recovery-codes/regenerate` | Генерирует **10 одноразовых кодов восстановления** формата `XXXX-XXXX` (алфавит `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` — однозначный, без `0`/`O`/`1`/`I`) |
| **Ключи Passkey** | `GET /api/v1/account/passkeys`, `POST /api/v1/account/passkeys/register/{options,finish}`, `DELETE /api/v1/account/passkeys/{credential_id}`, `POST /api/v1/account/passkeys/delete` | Зарегистрируйте минимум **два** Passkey для привилегированных учетных записей |
| **Социальные идентификаторы** | `GET /api/v1/account/identities`, `POST /api/v1/account/identities/link/{provider}`, `DELETE /api/v1/account/identities/{provider}`, `POST /api/v1/account/identities/unlink` | Отвязка последнего способа входа завершается ошибкой `cannot_unlink_last_method` |
| **Сессии** | `GET /api/v1/account/sessions`, `POST /api/v1/account/sessions/{revoke,revoke-others}` | Отзыв остальных сессий сохраняет активную сессию |
| **Подключенные приложения** | `GET /api/v1/account/applications`, `POST /api/v1/account/applications/revoke` | Немедленно аннулирует OAuth-гранты для указанного приложения |
| **Лента аудита** | `GET /api/v1/account/audit?limit=` | `limit` ограничивается диапазоном `1..100` (по умолчанию `50`) |
| **Собственные OAuth2-приложения (`0082`)** | `GET|POST /api/v1/account/oauth-apps`, `POST /api/v1/account/oauth-apps/{update,rotate-secret,delete}` | См. раздел 4 ниже |

---

## 4. Собственные OAuth2-приложения самообслуживания (миграция `0082`)

Обычные пользователи и внешние разработчики могут регистрировать собственные приложения OAuth 2.0 / OIDC непосредственно через **Портал учетной записи → OAuth-приложения** (`/api/v1/account/oauth-apps*`).

### Точные ограничения базы данных и безопасности (`0002` + `0076` + `0082`)

| Поле / Правило | Ограничение |
| --- | --- |
| **Квота на пользователя** | Максимум **`10`** собственных приложений на `owner_user_id` (превышение возвращает **`oauth_app_limit_reached`**) |
| **Генерируемый `client_id`** | Префикс **`nid_app_`** + 24 hex-символа (уникальный, `VARCHAR(64)`) |
| **Генерируемый `client_secret`** | Префикс **`nsec_`** + 48 hex-символов — **показывается один раз** при создании и ротации; хранится как **bcrypt cost 10** (`client_secret_hash`) |
| **Имя приложения `client_name`** | Макс. **`120` рун (символов)** на уровне API (`VARCHAR(191)` в БД) |
| **`redirect_uris`** | Макс. **`8` URI**, каждый **только по HTTPS**, макс. **`512` символов**, **без userinfo (`user:pass@`)**, **без `#fragment`** |
| **Фиксированный `client_type`** | Всегда **`confidential`** |
| **Фиксированные `allowed_grant_types`** | Всегда **`["authorization_code", "refresh_token"]`** |
| **Фиксированные `allowed_scopes`** | Всегда **`["openid", "profile", "email"]`** |
| **Экран согласия (`is_trusted`)** | Обеспечивается SQL-ограничением `CHECK (owner_user_id IS NULL OR is_trusted = false)` — пользователи **всегда** видят запрос согласия |
| **Хранение логотипа (`0076`)** | `logo_data` (`BYTEA`), `logo_mime`, `logo_updated_at` отдаются по адресу `/assets/clients/{client_id}/logo` |
| **Граница наименьших привилегий БД** | Рабочая роль `novus_id` имеет права **только SELECT** на `oauth_clients`; изменения выполняются строго через четыре функции `SECURITY DEFINER`: `novus_id_{create,update,rotate,delete}_owned_oauth_client` |
| **Каскадное удаление** | `owner_user_id REFERENCES users(nid_id) ON DELETE CASCADE` |

### Шаги интеграции собственного приложения
1. Создайте приложение в разделе **Портал учетной записи → OAuth-приложения** и немедленно скопируйте `nid_app_...` и `nsec_...`.
2. Укажите вашей OIDC-библиотеке адрес `https://id.domain.com/.well-known/openid-configuration`.
3. Направляйте пользователей через `/oauth/authorize` с параметрами `response_type=code`, `scope=openid profile email`, `state` и **PKCE `code_challenge_method=S256`**.
4. Обменивайте `code` на `POST /oauth/token` с помощью `client_secret_basic` или `client_secret_post` и `code_verifier` (помните, что срок действия кода авторизации составляет **`2 минуты`**).
5. Выполните ротацию `nsec_...` через **Rotate Secret** при компрометации — старый секрет немедленно аннулируется.

---

## 5. Экран профиля в панели (`/profile`, `ProfilePanelFeatureModule.vue`)

Всегда доступен каждому аутентифицированному пользователю панели (`panelRegistry.profile.module: null`).

### 5 вкладок профиля
1. **`overview`** — метаданные идентификации (`NID`, отображаемое имя, имя пользователя, `contact_email`, `date_of_birth`, аватар, Steam API key).
   - **Валидация:** аватар принимает `image/png`, `image/jpeg`, `image/webp`; `username` соответствует `^[a-zA-Z0-9_.-]{3,32}$`; форматы Steam ID соответствуют `^\d{8,20}$` или `^steam\s+\d{8,20}$`.
   - **Модальные окна:** `profile-username-modal` (`POST /api/profile/username`), `profile-access-request-modal` (отправляет заявку на права через `POST /api/users/orders/create` с полями `permission_key`, `instance_nids`, `instance_types`, `owner_only`, `shared_only`, `justification`).
2. **`security`** — модальное окно смены пароля (`profile-password-modal`: `currentPassword`, `newPassword`, `confirmPassword`), подключение/удаление TOTP (`mfaState.{totpCode,emailCode}` числовое, `maxlength=8`), а также два виджета, доступных **только в Go-рантайме**:
   - **`GoPasskeys.vue`** — просмотр, регистрация и отзыв WebAuthn Passkeys (для подтверждения изменений требуется **6-значный код TOTP `[0-9]{6}`**).
   - **`GoAPIKeys.vue`** — создание и отзыв персональных Bearer API-ключей (`name` `required`, `maxlength=120`; `days` TTL; требуется **6-значный код TOTP `[0-9]{6}`**). Немедленно скопируйте токен; передавайте в заголовке `Authorization: Bearer <TOKEN>`.
3. **`sessions`** — просмотр активных сессий, отзыв отдельной сессии (`POST /api/profile/sessions/revoke`) или отзыв всех остальных сессий (`POST /api/profile/sessions/revoke-others`).
4. **`social`** — просмотр/отвязка привязанных социальных идентификаторов (`POST /api/profile/social/unlink`) и авторизованных SSO-сервисов (`/api/profile/sso/services`, `/revoke`). Отвязка последнего способа входа возвращает `cannot_unlink_last_login_method`.
5. **`chronology`** — личная история активности и входов.

### Персональные SSH-ключи (`/api/client/account/ssh-keys*`)
Просмотр, добавление, генерация и удаление персональных публичных SSH-ключей, связанных с вашей учетной записью (управляется `internal/domains/profile`). Всегда храните сгенерированные приватные ключи в автономном защищенном хранилище.

### Полный список эндпоинтов профиля
`/api/profile` (`GET`), `/update`, `/avatar`, `/avatar/clear`, `/birthday-protocol`, `/password`, `/username`, `/sessions/revoke`, `/sessions/revoke-others`, `/social/unlink`, `/sso/services`, `/sso/services/revoke`, `/steam/api-key`, `/steam/api-key/clear`, `/api/auth/mfa/{challenge,enroll,register,remove,verify}`, `/api/auth/api-keys*`, `/api/auth/passkeys/*`, `/api/client/account/ssh-keys*`, `/api/users/orders/create`.
