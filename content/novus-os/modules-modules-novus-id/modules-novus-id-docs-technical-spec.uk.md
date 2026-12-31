---
id: module-novus-id-technical-spec
cluster: novus-os
category: modules-modules-novus-id
order: 50
status: active-standalone
version: 1.1.0
title: "NOVUS•ID SSO та OIDC-провайдер — технічна специфікація"
description: "Перевірений контракт маніфесту, належність до Go-домену, повний перелік файлів, мапа ендпоінтів OpenAPI 3.1 і статус підпису релізу для модуля novus-id."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/technical-spec.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO та OIDC-провайдер — технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `novus-id` |
| **Версія (`module.json` на диску)** | `1.1.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `identity` / `is_core=false` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\NovusId\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — чинне середовище виконання працює на Go `1.27`)* |
| **Встановлення під час первинного налаштування** | `false` |
| **Слот інтерфейсу** | Бічна панель (`route: /sso`, `icon: key-round`, `order: 13`, `label: sidebar.novus_id`) |
| **Залежності** | Немає |
| **Артефакти релізу (`releases/novus-id/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, без підпису sig) |

## 2. Належність до Go Control-Plane (`panel-core`)

- **Статус:** Активний (автономний Go-бінарник `novus-id` + `novusidadmin`)
- **Go-домен(и):** `internal/domains/novusid` (24 Go-файли, 80 маршрутів mux в автономному `cmd/novus-id`) + `internal/domains/novusidadmin` (10 Go-файлів, 25 маршрутів mux у `novus-panel`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **71 шлях**, **79 операцій**

## 3. Оголошені дозволи

- `auth:login`
- `auth:users:read`
- `auth:sessions:write`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (37 файлів)

- `Modules/NovusId/module.json`
- `Modules/NovusId/Database/Migrations/2026_10_07_000001_novus_id_full_surface_pg18.sql`
- `Modules/NovusId/Http/novus_id_http.php`
- `Modules/NovusId/Http/Controllers/AccountClaimController.php`
- `Modules/NovusId/Http/Controllers/OidcServerController.php`
- `Modules/NovusId/Http/Controllers/SocialAuthController.php`
- `Modules/NovusId/Http/Controllers/SsoAdminController.php`
- `Modules/NovusId/Http/Controllers/SsoMailController.php`
- `Modules/NovusId/Http/Middleware/PkceValidationMiddleware.php`
- `Modules/NovusId/Http/Middleware/SsoClientAuthMiddleware.php`
- `Modules/NovusId/Providers/novus_id.php`
- `Modules/NovusId/Resources/js/components/AccountCompletionModal.vue`
- `Modules/NovusId/Resources/js/components/ClientEditorModal.vue`
- `Modules/NovusId/Resources/js/components/MailGatewayTab.vue`
- `Modules/NovusId/Resources/js/components/ProvidersConfigModal.vue`
- `Modules/NovusId/Resources/js/components/SsoDialog.vue`
- `Modules/NovusId/Resources/js/views/PasskeyEnrollView.vue`
- `Modules/NovusId/Resources/js/views/SsoAuthPublicView.vue`
- `Modules/NovusId/Resources/js/views/SsoPortalView.vue`
- `Modules/NovusId/Resources/js/views/SsoSettingsView.vue`
- `Modules/NovusId/Routes/api.php`
- `Modules/NovusId/Services/AccessManagerService.php`
- `Modules/NovusId/Services/AccountLinkingService.php`
- `Modules/NovusId/Services/ClientManagementService.php`
- `Modules/NovusId/Services/EmailDispatcherService.php`
- `Modules/NovusId/Services/IdentityProviderService.php`
- `Modules/NovusId/Services/IssuerTlsProvisioningService.php`
- `Modules/NovusId/Services/JwksTokenSignerService.php`
- `Modules/NovusId/Services/OidcServerService.php`
- `Modules/NovusId/Services/novus_id_services.php`
- *... та ще 7 файлів*

### `src/Frontend/` (13 файлів)

- `entry.js`
- `novus-os-logo.webp`
- `style.css`
- `Auth/AppShell.vue`
- `Auth/GoLogin.vue`
- `Auth/style.css`
- `NovusId/components/ClientEditorModal.vue`
- `NovusId/components/MailGatewayTab.vue`
- `NovusId/components/ProvidersConfigModal.vue`
- `NovusId/utils/providerIcons.js`
- `NovusId/utils/ssoApi.js`
- `NovusId/views/SsoSettingsView.vue`
- `Views/auth.php`

### `database/` (2 файли)

- `migrations/0002_novus_id_sso_oauth2_pg18.sql`
- `migrations/0003_novus_id_runtime_pg18.sql`

### `tests/` (1 файл)

- `frontend-smoke.mjs`

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Активна матриця ендпоінтів OpenAPI 3.1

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
| `GET`, `POST` | `/api/novusid/admin/external` | Читання динамічної конфігурації зовнішнього OIDC SSO з `panel_settings` |
| `POST` | `/api/novusid/admin/external/probe` | Перевірка ендпоінта виявлення зовнішнього видавця OIDC |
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
| `GET` | `/api/v1/account/applications` | Список підключених OAuth-застосунків |
| `POST` | `/api/v1/account/applications/revoke` | Відкликання гранту OAuth-застосунку та його токенів |
| `GET` | `/api/v1/account/audit` | Список нещодавніх подій аудиту безпеки облікового запису з IP та відомостями про пристрій |
| `GET` | `/api/v1/account/identities` | Список прив'язаних соціальних облікових записів і доступних провайдерів |
| `POST` | `/api/v1/account/identities/link/{provider}` | Початок прив'язки соціального провайдера посвідчень до автентифікованого облікового запису |
| `POST` | `/api/v1/account/identities/unlink` | Відв'язка соціального провайдера посвідчень (блокує видалення останнього способу входу) |
| `DELETE` | `/api/v1/account/identities/{provider}` | Відв'язка соціального провайдера посвідчень (блокує видалення останнього способу входу) |
| `GET`, `POST` | `/api/v1/account/oauth-apps` | Список власних OAuth2-застосунків самообслуговування для поточного користувача |
| `POST` | `/api/v1/account/oauth-apps/delete` | Видалення власного OAuth2-застосунку |
| `POST` | `/api/v1/account/oauth-apps/rotate-secret` | Ротація секрету клієнта для власного OAuth2-застосунку |
| `POST` | `/api/v1/account/oauth-apps/update` | Оновлення URI перенаправлення або метаданих для власного OAuth2-застосунку |
| `GET` | `/api/v1/account/overview` | Повний огляд облікового запису NOVUS-ID (профіль, прив'язані ідентифікатори, Passkey, сесії, застосунки, аудит) |
| `GET` | `/api/v1/account/passkeys` | Список активних WebAuthn Passkey для облікового запису |
| `POST` | `/api/v1/account/passkeys/delete` | Відкликання Passkey (блокує видалення останнього способу входу) |
| `POST` | `/api/v1/account/passkeys/register/finish` | Завершення реєстрації WebAuthn Passkey |
| `POST` | `/api/v1/account/passkeys/register/options` | Початок реєстрації WebAuthn Passkey |
| `DELETE` | `/api/v1/account/passkeys/{credential_id}` | Відкликання Passkey (блокує видалення останнього способу входу) |
| `POST` | `/api/v1/account/password` | Зміна пароля облікового запису з покроковим підтвердженням MFA |
| `GET`, `PATCH`, `POST` | `/api/v1/account/profile` | Читання профілю облікового запису NOVUS-ID |
| `GET` | `/api/v1/account/sessions` | Список активних сесій облікового запису з реальним IP та розібраними метаданими пристрою |
| `POST` | `/api/v1/account/sessions/revoke` | Відкликання конкретної сесії |
| `POST` | `/api/v1/account/sessions/revoke-others` | Відкликання всіх сесій, крім поточної |
| `POST` | `/api/v1/account/totp/confirm` | Підтвердження прив'язки TOTP та видача 10 одноразових кодів відновлення |
| `POST` | `/api/v1/account/totp/disable` | Вимкнення TOTP та очищення кодів відновлення з покроковим підтвердженням |
| `POST` | `/api/v1/account/totp/recovery-codes/regenerate` | Повторне генерування 10 одноразових кодів відновлення з покроковим підтвердженням |
| `POST` | `/api/v1/account/totp/reset` | Атомарне скидання секрету TOTP та повторне генерування кодів відновлення |
| `GET`, `POST` | `/api/v1/account/totp/setup` | Ініціалізація секрету та виклику прив'язки TOTP |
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

## 6. Примітки щодо перевірки та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів потребують наявності `.tar.gz`, `.sha256` та підпису RSA-SHA256 `.sig.json`, підписаного ключем з ідентифікатором `sgc-novus-modules`, перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження для цього модуля:

- В архіві релізу `releases/novus-id/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі зазначена версія `1.0.0`.
- Вкладений застарілий маніфест `src/Backend/Modules/NovusId/module.json` досі оголошує `version: 0.1.0` (`beta`).
- Між `src/Backend/Modules/NovusId/Resources/js/` та `src/Frontend/NovusId/` існують дубльовані компоненти Vue.
- Імена дозволів у `module.json` використовують синтаксис із двокрапкою (`auth:login`, `auth:users:read`, `auth:sessions:write`) замість `platform.*`.
