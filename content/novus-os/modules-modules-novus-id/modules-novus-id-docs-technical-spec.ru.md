---
id: module-novus-id-technical-spec
cluster: novus-os
category: modules-modules-novus-id
order: 50
status: active-standalone
version: 1.1.0
title: "NOVUS•ID SSO и OIDC-провайдер — техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность к Go-домену, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релиза для модуля novus-id."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/technical-spec.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO и OIDC-провайдер — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `novus-id` |
| **Версия (`module.json` на диске)** | `1.1.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `identity` / `is_core=false` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\NovusId\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — действующая среда выполнения работает на Go `1.27`)* |
| **Установка при первичной настройке** | `false` |
| **Слот интерфейса** | Боковая панель (`route: /sso`, `icon: key-round`, `order: 13`, `label: sidebar.novus_id`) |
| **Зависимости** | Нет |
| **Артефакты релиза (`releases/novus-id/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, без подписи sig) |

## 2. Принадлежность к Go Control-Plane (`panel-core`)

- **Статус:** Активен (автономный Go-бинарник `novus-id` + `novusidadmin`)
- **Go-домен(ы):** `internal/domains/novusid` (24 Go-файла, 80 маршрутов mux в автономном `cmd/novus-id`) + `internal/domains/novusidadmin` (10 Go-файлов, 25 маршрутов mux в `novus-panel`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **71 путь**, **79 операций**

## 3. Объявленные разрешения

- `auth:login`
- `auth:users:read`
- `auth:sessions:write`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (37 файлов)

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
- *... и ещё 7 файлов*

### `src/Frontend/` (13 файлов)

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

### `database/` (2 файла)

- `migrations/0002_novus_id_sso_oauth2_pg18.sql`
- `migrations/0003_novus_id_runtime_pg18.sql`

### `tests/` (1 файл)

- `frontend-smoke.mjs`

### `src/Agent/` (0 файлов)

*(отсутствуют)*

## 5. Активная матрица эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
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
| `GET`, `POST` | `/api/novusid/admin/external` | Чтение динамической конфигурации внешнего OIDC SSO из `panel_settings` |
| `POST` | `/api/novusid/admin/external/probe` | Проверка эндпоинта обнаружения внешнего издателя OIDC |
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
| `GET` | `/api/v1/account/applications` | Список подключённых OAuth-приложений |
| `POST` | `/api/v1/account/applications/revoke` | Отзыв гранта OAuth-приложения и его токенов |
| `GET` | `/api/v1/account/audit` | Список недавних событий аудита безопасности учётной записи с IP и сведениями об устройстве |
| `GET` | `/api/v1/account/identities` | Список привязанных социальных учётных записей и доступных провайдеров |
| `POST` | `/api/v1/account/identities/link/{provider}` | Начало привязки социального провайдера удостоверений к аутентифицированной учётной записи |
| `POST` | `/api/v1/account/identities/unlink` | Отвязка социального провайдера удостоверений (блокирует удаление последнего способа входа) |
| `DELETE` | `/api/v1/account/identities/{provider}` | Отвязка социального провайдера удостоверений (блокирует удаление последнего способа входа) |
| `GET`, `POST` | `/api/v1/account/oauth-apps` | Список принадлежащих текущему пользователю OAuth2-приложений самообслуживания |
| `POST` | `/api/v1/account/oauth-apps/delete` | Удаление собственного OAuth2-приложения |
| `POST` | `/api/v1/account/oauth-apps/rotate-secret` | Ротация секрета клиента для собственного OAuth2-приложения |
| `POST` | `/api/v1/account/oauth-apps/update` | Обновление URI перенаправления или метаданных для собственного OAuth2-приложения |
| `GET` | `/api/v1/account/overview` | Полный обзор учётной записи NOVUS-ID (профиль, привязанные идентификаторы, Passkey, сессии, приложения, аудит) |
| `GET` | `/api/v1/account/passkeys` | Список активных WebAuthn Passkey для учётной записи |
| `POST` | `/api/v1/account/passkeys/delete` | Отзыв Passkey (блокирует удаление последнего способа входа) |
| `POST` | `/api/v1/account/passkeys/register/finish` | Завершение регистрации WebAuthn Passkey |
| `POST` | `/api/v1/account/passkeys/register/options` | Начало регистрации WebAuthn Passkey |
| `DELETE` | `/api/v1/account/passkeys/{credential_id}` | Отзыв Passkey (блокирует удаление последнего способа входа) |
| `POST` | `/api/v1/account/password` | Смена пароля учётной записи с пошаговым подтверждением MFA |
| `GET`, `PATCH`, `POST` | `/api/v1/account/profile` | Чтение профиля учётной записи NOVUS-ID |
| `GET` | `/api/v1/account/sessions` | Список активных сессий учётной записи с реальным IP и разобранными метаданными устройства |
| `POST` | `/api/v1/account/sessions/revoke` | Отзыв конкретной сессии |
| `POST` | `/api/v1/account/sessions/revoke-others` | Отзыв всех сессий, кроме текущей |
| `POST` | `/api/v1/account/totp/confirm` | Подтверждение привязки TOTP и выдача 10 одноразовых кодов восстановления |
| `POST` | `/api/v1/account/totp/disable` | Отключение TOTP и очистка кодов восстановления с пошаговым подтверждением |
| `POST` | `/api/v1/account/totp/recovery-codes/regenerate` | Повторная генерация 10 одноразовых кодов восстановления с пошаговым подтверждением |
| `POST` | `/api/v1/account/totp/reset` | Атомарный сброс секрета TOTP и повторная генерация кодов восстановления |
| `GET`, `POST` | `/api/v1/account/totp/setup` | Инициализация секрета и вызова привязки TOTP |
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

## 6. Примечания по проверке и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия `.tar.gz`, `.sha256` и подписи RSA-SHA256 `.sig.json`, подписанной ключом с идентификатором `sgc-novus-modules`, перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения для данного модуля:

- В архиве релиза `releases/novus-id/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` всё ещё указана версия `1.0.0`.
- Вложенный устаревший манифест `src/Backend/Modules/NovusId/module.json` всё ещё объявляет `version: 0.1.0` (`beta`).
- Между `src/Backend/Modules/NovusId/Resources/js/` и `src/Frontend/NovusId/` существуют дублирующиеся компоненты Vue.
- Имена разрешений в `module.json` используют синтаксис с двоеточием (`auth:login`, `auth:users:read`, `auth:sessions:write`) вместо `platform.*`.
