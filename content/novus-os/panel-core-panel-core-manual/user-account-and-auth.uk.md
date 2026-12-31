---
id: user-account-and-auth
cluster: novus-os
category: panel-core-panel-core-manual
order: 20
status: active
version: 0.12.1-dev
title: Обліковий запис, NOVUS•ID та автентифікація
description: "Вичерпний посібник щодо /login, строків дії та маршрутів автономного novus-id OIDC, порталу облікового запису, TOTP/Passkeys, прив'язки соцмереж, власних OAuth2-застосунків (0082), профілю панелі /profile (усі 5 вкладок), API-ключів та SSH-ключів."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/account-and-auth.md
managed_by: sync_private_docs
---
# Обліковий запис, NOVUS•ID та автентифікація

Кожен користувач NOVUS-OS має незмінний внутрішній ідентифікатор **UUIDv7** (`nid_id`) і людиночитабельний монотонний публічний ідентифікатор **`NID-`** (наприклад, **`NID-0000000`**, що завжди резервується `novus-installer` `v0.2.4-dev+` для початкового облікового запису `global_admin`).

Автентифікація охоплює дві поверхні:
1. **Вхід до панелі та профіль** (`https://panel.domain.com/login` і `/profile`, обслуговуються `novus-panel`).
2. **Автономний OIDC-провайдер і портал облікового запису NOVUS•ID** (`https://id.domain.com`, loopback `127.0.0.1:18086`, обслуговується `novus-id`).

---

## 1. Вхід до панелі (`https://panel.domain.com/login`, `GoLogin.vue`)

Go-сервер додає прапорці можливостей у `/login` (`data-passkeys="enabled"`, `data-sso="enabled"`, `data-sso-only="enabled"` за примусового режиму) і застосовує тему без мерехтіння (`localStorage['sgc.mode']`: `light` / `dark` / `system`) разом із перемикачем мови (`en` / `ru` / `uk`).

### Доступні сценарії входу

| Режим | Поля форми та клієнтська валідація | Ендпоінт(и) |
| --- | --- | --- |
| **Пароль (+ умовний TOTP)** | `login` (`required`, `maxlength=191`), `password` (`required`); якщо активна 2FA: `totp` (`inputmode="numeric"`, `pattern="[0-9]{6}"`, `maxlength=6`, `required`) | `POST /api/auth/login` |
| **WebAuthn Passkey** | Використовує браузерний `PublicKeyCredential.parseRequestOptionsFromJSON`. Обов'язково для облікових записів із роллю **`system_admin`** (інакше `identity_mfa_unavailable`). | `POST /api/auth/passkeys/login/options`, `POST /api/auth/passkeys/login` |
| **Переспрямування SSO** | Переспрямовує на `novus-id` або налаштованого зовнішнього OIDC-провайдера з використанням Authorization Code + PKCE `S256` | `GET /api/auth/sso/start` → `GET /api/auth/sso/callback` |
| **Крок MFA для SSO (`?step=mfa`)** | Завершує перевірку TOTP після зворотного виклику зовнішнього SSO | `POST /api/auth/sso/mfa` |
| **Перевірка сесії** | Завантажує профіль автентифікованого облікового запису під час ініціалізації сторінки | `GET /api/auth/me` |

### Примусовий SSO та аварійний обхід (`?local=1`)
Коли увімкнено `enforce_panel_login` (`panel_settings`, перезавантажується без перезапуску) або `NOVUS_SSO_ONLY=true`, перехід на `/login` автоматично переспрямовує на `/api/auth/sso/start`, **якщо тільки** не передано один із наведених нижче параметрів запиту:
- **`?local=1`** — аварійний обхід для локального входу (збережіть цей URL у командному ранбуку!)
- **`?sso=failed`** — відображає форму входу з повідомленням про помилку замість зациклення
- **`?step=mfa`** — відображає крок перевірки SSO MFA

---

## 2. Автономний OIDC-провайдер NOVUS•ID (`https://id.domain.com`)

### Параметри протоколу (`internal/domains/novusid/protocol.go`)

| Параметр | Значення |
| --- | --- |
| **Алгоритм підпису** | `RS256` (приватний ключ `/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) |
| **Метод PKCE** | `S256` |
| **Термін дії коду авторизації** | **`2 хвилини`** |
| **Термін дії токена доступу (access token)** | **`5 хвилин`** |
| **Термін дії токена оновлення (refresh token)** | **`24 години`** |
| **Підтримувані області (scopes)** | `openid`, `profile`, `email`, `account.manage` |
| **Підтримувані типи грантів** | `authorization_code`, `refresh_token`, `client_credentials` |
| **Методи автентифікації ендпоінта токенів** | `client_secret_basic`, `client_secret_post`, `none` |
| **Попередньо налаштовані довірені системні клієнти (`0002`)** | `novus-panel` (`public`, redirect `["/api/auth/sso/callback"]`, scopes `openid profile email roles`), `novus-life` (`confidential`, дозволяє `client_credentials`) |
| **Зовнішній доступ до `/health`** | Заблоковано Nginx (`404`); опитуйте `http://127.0.0.1:18086/health` локально |

### Маршрути OIDC та вбудованого вебінтерфейсу

| Поверхня | Маршрут(и) | Примітки |
| --- | --- | --- |
| **Discovery та JWKS** | `GET /.well-known/openid-configuration`, `GET /.well-known/jwks.json` | Включає виведені з обігу ключі з `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS` під час ротації |
| **Ендпоінти OAuth 2.0** | `GET|POST /oauth/authorize`, `GET|POST /oauth/consent`, `POST /oauth/token`, `POST /oauth/revoke`, `GET|POST /oauth/userinfo`, `GET|POST /oauth/logout` | Помилки протоколу повертаються у форматі `{"error": "<code>"}` |
| **Вхід і шлюз** | `GET|POST /login`, `GET /auth/ui`, `POST /auth/login`, `POST /auth/passkey/{options,login}`, `GET /auth/gateway` | Кореневий `GET /` переспрямовує на `NOVUS_ID_PUBLIC_SITE` |
| **Самостійна реєстрація** | `GET|POST /register` | Підключається **лише** коли `NOVUS_ID_REGISTRATION_ENABLED=true` |
| **Завершення профілю** | `GET|POST /auth/complete-profile`, `POST /auth/complete-profile/{send-otp,verify-otp}` | Використовується після входу через соцмережі, якщо email/профіль не заповнено |
| **Відновлення пароля** | `GET|POST /auth/recovery`, `POST /auth/recovery/{send-otp,reset}` | Потребує налаштованого поштового шлюзу; резервна CLI-команда: `novus-id recover-panel-password <NID>` |
| **Авторизація через соцмережі** | `GET /auth/social/providers`, `GET /auth/login/{provider}`, `GET /auth/social/link/{provider}`, `GET /auth/social/redirect`, `GET /auth/social/callback` | Підтримувані провайдери: `telegram`, `steam`, `google`, `discord`, `github`, `microsoft`, `gitlab`, `apple`, `custom_oidc` |
| **Сторінки порталу облікового запису** | `GET /account`, `POST /account/password`, `POST /account/sessions/revoke`, `POST /account/applications/revoke`, `GET|POST /account/totp`, `POST /account/totp/disable`, `GET /account/passkeys/enroll` | Потребує активної cookie `__Host-novus_id_session` |
| **Ресурси (Assets)** | `GET /assets/clients/{client_id}/logo`, `GET /assets/novus-id-mark.png`, `GET /favicon.ico` | Логотипи клієнтів зберігаються в `oauth_clients.logo_data` (`0076`) |

---

## 3. JSON API самообслуговування порталу облікового запису (`/api/v1/account/*`)

Автентифікація виконується або за допомогою Bearer-токена з областю **`account.manage`**, або через cookie `__Host-novus_id_session`. **Запити, що змінюють стан, суворо вимагають збігу заголовка `Origin` із `NOVUS_ID_ISSUER`.** Відповіді повертаються у форматі `{"ok": true, "data": ...}` або `{"ok": false, "error": {"code": ..., "message": ...}}`.

| Функція | Ендпоінт(и) | Точні правила та валідація |
| --- | --- | --- |
| **Огляд** | `GET /api/v1/account/overview` | Повертає `profile`, `identities`, `available_providers`, `passkeys`, `sessions`, `applications` та `audit` |
| **Профіль** | `GET|PATCH|POST /api/v1/account/profile` | `display_name` (`<= 191`), `avatar_url` (`http`/`https`, `<= 1024`), `language_pref` (`en` \| `ru` \| `uk`), `email` (перемикання лише між підтвердженими канонічними псевдонімами) |
| **Пароль** | `POST /api/v1/account/password` | Довжина **`12–72` байти**; потрібна **підвищена перевірка (step-up) за `totp` або `recovery_code`** |
| **TOTP і коди відновлення** | `GET|POST /api/v1/account/totp/setup`, `POST /api/v1/account/totp/{confirm,reset,disable}`, `POST /api/v1/account/totp/recovery-codes/regenerate` | Генерує **10 одноразових кодів відновлення** формату `XXXX-XXXX` (алфавіт `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` — однозначний, без `0`/`O`/`1`/`I`) |
| **Ключі Passkey** | `GET /api/v1/account/passkeys`, `POST /api/v1/account/passkeys/register/{options,finish}`, `DELETE /api/v1/account/passkeys/{credential_id}`, `POST /api/v1/account/passkeys/delete` | Зареєструйте щонайменше **два** Passkey для привілейованих облікових записів |
| **Соціальні ідентифікатори** | `GET /api/v1/account/identities`, `POST /api/v1/account/identities/link/{provider}`, `DELETE /api/v1/account/identities/{provider}`, `POST /api/v1/account/identities/unlink` | Відв'язування останнього способу входу завершується помилкою `cannot_unlink_last_method` |
| **Сесії** | `GET /api/v1/account/sessions`, `POST /api/v1/account/sessions/{revoke,revoke-others}` | Відкликання решти сесій зберігає активну сесію |
| **Підключені застосунки** | `GET /api/v1/account/applications`, `POST /api/v1/account/applications/revoke` | Негайно анулює OAuth-гранти для зазначеного застосунку |
| **Стрічка аудиту** | `GET /api/v1/account/audit?limit=` | `limit` обмежується діапазоном `1..100` (типово `50`) |
| **Власні OAuth2-застосунки (`0082`)** | `GET|POST /api/v1/account/oauth-apps`, `POST /api/v1/account/oauth-apps/{update,rotate-secret,delete}` | Див. розділ 4 нижче |

---

## 4. Власні OAuth2-застосунки самообслуговування (міграція `0082`)

Звичайні користувачі та зовнішні розробники можуть реєструвати власні застосунки OAuth 2.0 / OIDC безпосередньо в розділі **Портал облікового запису → OAuth-застосунки** (`/api/v1/account/oauth-apps*`).

### Точні обмеження бази даних і безпеки (`0002` + `0076` + `0082`)

| Поле / Правило | Обмеження |
| --- | --- |
| **Квота на користувача** | Максимум **`10`** власних застосунків на `owner_user_id` (перевищення викликає **`oauth_app_limit_reached`**) |
| **Згенерований `client_id`** | Префікс **`nid_app_`** + 24 hex-символи (унікальний, `VARCHAR(64)`) |
| **Згенерований `client_secret`** | Префікс **`nsec_`** + 48 hex-символів — **показується один раз** під час створення та ротації; зберігається як **bcrypt cost 10** (`client_secret_hash`) |
| **Назва застосунку `client_name`** | Макс. **`120` рун (символів)** на рівні API (`VARCHAR(191)` у БД) |
| **`redirect_uris`** | Макс. **`8` URI**, кожен **лише через HTTPS**, макс. **`512` символів**, **без userinfo (`user:pass@`)**, **без `#fragment`** |
| **Фіксований `client_type`** | Завжди **`confidential`** |
| **Фіксовані `allowed_grant_types`** | Завжди **`["authorization_code", "refresh_token"]`** |
| **Фіксовані `allowed_scopes`** | Завжди **`["openid", "profile", "email"]`** |
| **Екран згоди (`is_trusted`)** | Забезпечується SQL-обмеженням `CHECK (owner_user_id IS NULL OR is_trusted = false)` — користувачі **завжди** бачать запит згоди |
| **Зберігання логотипа (`0076`)** | `logo_data` (`BYTEA`), `logo_mime`, `logo_updated_at` віддаються за адресою `/assets/clients/{client_id}/logo` |
| **Межа найменших привілеїв БД** | Робоча роль `novus_id` має права **лише SELECT** на `oauth_clients`; зміни виконуються суворо через чотири функції `SECURITY DEFINER`: `novus_id_{create,update,rotate,delete}_owned_oauth_client` |
| **Каскадне видалення** | `owner_user_id REFERENCES users(nid_id) ON DELETE CASCADE` |

### Кроки інтеграції власного застосунку
1. Створіть застосунок у розділі **Портал облікового запису → OAuth-застосунки** та негайно скопіюйте `nid_app_...` і `nsec_...`.
2. Вкажіть вашій OIDC-бібліотеці адресу `https://id.domain.com/.well-known/openid-configuration`.
3. Направляйте користувачів через `/oauth/authorize` із параметрами `response_type=code`, `scope=openid profile email`, `state` та **PKCE `code_challenge_method=S256`**.
4. Обмінюйте `code` на `POST /oauth/token` за допомогою `client_secret_basic` або `client_secret_post` і `code_verifier` (пам'ятайте, що термін дії коду авторизації становить **`2 хвилини`**).
5. Виконайте ротацію `nsec_...` через **Rotate Secret** у разі компрометації — старий секрет негайно анулюється.

---

## 5. Екран профілю в панелі (`/profile`, `ProfilePanelFeatureModule.vue`)

Завжди доступний кожному автентифікованому користувачеві панелі (`panelRegistry.profile.module: null`).

### 5 вкладок профілю
1. **`overview`** — метадані ідентифікації (`NID`, відображуване ім'я, ім'я користувача, `contact_email`, `date_of_birth`, аватар, Steam API key).
   - **Валідація:** аватар приймає `image/png`, `image/jpeg`, `image/webp`; `username` відповідає `^[a-zA-Z0-9_.-]{3,32}$`; формати Steam ID відповідають `^\d{8,20}$` або `^steam\s+\d{8,20}$`.
   - **Модальні вікна:** `profile-username-modal` (`POST /api/profile/username`), `profile-access-request-modal` (надсилає заявку на права через `POST /api/users/orders/create` із полями `permission_key`, `instance_nids`, `instance_types`, `owner_only`, `shared_only`, `justification`).
2. **`security`** — модальне вікно зміни пароля (`profile-password-modal`: `currentPassword`, `newPassword`, `confirmPassword`), підключення/видалення TOTP (`mfaState.{totpCode,emailCode}` числове, `maxlength=8`), а також два віджети, доступні **лише в Go-рантаймі**:
   - **`GoPasskeys.vue`** — перегляд, реєстрація та відкликання WebAuthn Passkeys (для підтвердження змін потрібен **6-значний код TOTP `[0-9]{6}`**).
   - **`GoAPIKeys.vue`** — створення та відкликання персональних Bearer API-ключів (`name` `required`, `maxlength=120`; `days` TTL; потрібен **6-значний код TOTP `[0-9]{6}`**). Негайно скопіюйте токен; передавайте в заголовку `Authorization: Bearer <TOKEN>`.
3. **`sessions`** — перегляд активних сесій, відкликання окремої сесії (`POST /api/profile/sessions/revoke`) або відкликання всіх інших сесій (`POST /api/profile/sessions/revoke-others`).
4. **`social`** — перегляд/відв'язування прив'язаних соціальних ідентифікаторів (`POST /api/profile/social/unlink`) та авторизованих SSO-сервісів (`/api/profile/sso/services`, `/revoke`). Відв'язування останнього способу входу повертає `cannot_unlink_last_login_method`.
5. **`chronology`** — особиста історія активності та входів.

### Персональні SSH-ключі (`/api/client/account/ssh-keys*`)
Перегляд, додавання, генерація та видалення персональних публічних SSH-ключів, пов'язаних із вашим обліковим записом (керується `internal/domains/profile`). Завжди зберігайте згенеровані приватні ключі в автономному захищеному сховищі.

### Повний перелік ендпоінтів профілю
`/api/profile` (`GET`), `/update`, `/avatar`, `/avatar/clear`, `/birthday-protocol`, `/password`, `/username`, `/sessions/revoke`, `/sessions/revoke-others`, `/social/unlink`, `/sso/services`, `/sso/services/revoke`, `/steam/api-key`, `/steam/api-key/clear`, `/api/auth/mfa/{challenge,enroll,register,remove,verify}`, `/api/auth/api-keys*`, `/api/auth/passkeys/*`, `/api/client/account/ssh-keys*`, `/api/users/orders/create`.
