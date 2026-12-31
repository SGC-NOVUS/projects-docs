---
id: module-security-technical-spec
cluster: novus-os
category: modules-modules-security
order: 50
status: active
version: 1.0.0
title: "Security Hub, аутентификация, межсетевой экран и мастер-ключ — техническая спецификация"
description: "Подтверждённый контракт манифеста, принадлежность Go-домена, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релиза для модуля security."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/technical-spec.md
managed_by: sync_private_docs
translation_status: translated
---
# Security Hub, аутентификация, межсетевой экран и мастер-ключ — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `security` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `security` / `is_core=true` |
| **Режим среды выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Security\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — рабочая среда выполнения Go `1.27`)* |
| **Доступен для установки при настройке** | `false` |
| **Слот UI** | Боковое меню (`route: /security`, `icon: shield-check`, `order: 14`, `label: sidebar.security`) |
| **Зависимости** | Нет |
| **Артефакты релиза (`releases/security/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Принадлежность Control-Plane Go (`panel-core`)

- **Статус:** Активен (Control-Plane Go)
- **Go-домен(ы):** `internal/domains/security` (23 Go-файла; 19 `/api/security/*` + 34 `/api/auth/*` + `GET /api/client/account`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **54 пути**, **55 операций**

## 3. Объявленные разрешения

- `platform.security.read`
- `platform.security.manage`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (29 файлов)

- `Controllers/SecurityController.php`
- `Controllers/SecurityHubController.php`
- `Routes/api_security_hub.php`
- `Routes/api_security_hub_2fa.php`
- `Services/Security/Bip39Service.php`
- `Services/Security/BlindIndexService.php`
- `Services/Security/BruteForceProtector.php`
- `Services/Security/CloudflareKmsDeployerService.php`
- `Services/Security/Encrypter.php`
- `Services/Security/EnvelopeEncryptionService.php`
- `Services/Security/Fail2BanManager.php`
- `Services/Security/FirewallManager.php`
- `Services/Security/IntegrationSecretService.php`
- `Services/Security/MasterKeyManagerFactory.php`
- `Services/Security/PermissionGuard.php`
- `Services/Security/SecretsManagerService.php`
- `Services/Security/SecretsRotationService.php`
- `Services/Security/SecurityEntranceService.php`
- `Services/Security/SecurityRuntimeService.php`
- `Services/Security/SshManager.php`
- `Services/Security/SudoGuard.php`
- `Services/Security/TwoFactorGate.php`
- `Services/Security/MasterKey/AppArmorProfileService.php`
- `Services/Security/MasterKey/CloudflareZeroDiskKmsMasterKeyBackend.php`
- `Services/Security/MasterKey/HardwareFingerprintService.php`
- `Services/Security/MasterKey/HybridAutoUnsealMasterKeyBackend.php`
- `Services/Security/MasterKey/MasterKeyBackendInterface.php`
- `Services/Security/MasterKey/ProcessMemoryGuardService.php`
- `Services/Security/MasterKey/Tpm2SealedMasterKeyBackend.php`

### `src/Frontend/` (3 файла)

- `Security/routes.ts`
- `Security/style.css`
- `Security/views/SecurityIndex.vue`

### `database/` (0 файлов)

*(нет)*

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Матрица активных эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/auth/api-keys` | GET /api/auth/api-keys |
| `POST` | `/api/auth/api-keys/delete` | POST /api/auth/api-keys/delete |
| `POST` | `/api/auth/api-keys/generate` | POST /api/auth/api-keys/generate |
| `POST` | `/api/auth/api-keys/revoke` | POST /api/auth/api-keys/revoke |
| `POST` | `/api/auth/login` | Вход в панель |
| `GET` | `/api/auth/login/{provider}` | GET /api/auth/login/{provider} |
| `POST` | `/api/auth/logout` | Очистка сессии браузера |
| `GET` | `/api/auth/me` | Получение пользователя текущей сессии |
| `POST` | `/api/auth/mfa/challenge` | POST /api/auth/mfa/challenge |
| `POST` | `/api/auth/mfa/enroll` | POST /api/auth/mfa/enroll |
| `GET` | `/api/auth/mfa/profile` | GET /api/auth/mfa/profile |
| `POST` | `/api/auth/mfa/register` | POST /api/auth/mfa/register |
| `POST` | `/api/auth/mfa/remove` | POST /api/auth/mfa/remove |
| `POST` | `/api/auth/mfa/verify` | POST /api/auth/mfa/verify |
| `POST` | `/api/auth/panel/login` | POST /api/auth/panel/login |
| `GET` | `/api/auth/panel/me` | GET /api/auth/panel/me |
| `POST` | `/api/auth/panel/totp/verify` | POST /api/auth/panel/totp/verify |
| `POST` | `/api/auth/passkeys/list` | Список активных Go passkeys для текущей учётной записи |
| `POST` | `/api/auth/passkeys/login` | Вход с использованием passkey и TOTP |
| `POST` | `/api/auth/passkeys/login/options` | Начало входа по passkey |
| `POST` | `/api/auth/passkeys/register` | Завершение регистрации Go passkey |
| `POST` | `/api/auth/passkeys/register/options` | Начало регистрации Go passkey |
| `POST` | `/api/auth/passkeys/revoke` | Отзыв Go passkey, принадлежащего текущей учётной записи |
| `POST` | `/api/auth/passkeys/verify` | Проверка зарегистрированного passkey в текущей сессии |
| `POST` | `/api/auth/passkeys/verify/options` | Начало проверки passkey для текущей сессии |
| `POST` | `/api/auth/password` | POST /api/auth/password |
| `GET` | `/api/auth/permissions-manifest` | GET /api/auth/permissions-manifest |
| `GET` | `/api/auth/social/callback` | GET /api/auth/social/callback |
| `GET` | `/api/auth/social/providers` | GET /api/auth/social/providers |
| `GET` | `/api/auth/social/redirect` | GET /api/auth/social/redirect |
| `POST` | `/api/auth/social/unlink` | POST /api/auth/social/unlink |
| `GET`, `POST` | `/api/auth/sso/callback` | GET /api/auth/sso/callback |
| `POST` | `/api/auth/sso/mfa` | Завершение локальной проверки 2FA панели после callback NOVUS-ID SSO |
| `GET` | `/api/auth/sso/start` | GET /api/auth/sso/start |
| `GET` | `/api/client/account` | Чтение учётной записи, привязанной к Go API-ключу |
| `POST` | `/api/security/2fa/callback` | POST /api/security/2fa/callback |
| `GET` | `/api/security/2fa/status` | GET /api/security/2fa/status |
| `GET` | `/api/security/entrance` | GET /api/security/entrance |
| `POST` | `/api/security/entrance/save` | POST /api/security/entrance/save |
| `GET` | `/api/security/fail2ban/jails` | GET /api/security/fail2ban/jails |
| `GET` | `/api/security/fail2ban/status` | GET /api/security/fail2ban/status |
| `POST` | `/api/security/fail2ban/unban` | POST /api/security/fail2ban/unban |
| `POST` | `/api/security/firewall/add` | POST /api/security/firewall/add |
| `POST` | `/api/security/firewall/disable` | POST /api/security/firewall/disable |
| `POST` | `/api/security/firewall/enable` | POST /api/security/firewall/enable |
| `POST` | `/api/security/firewall/remove` | POST /api/security/firewall/remove |
| `GET` | `/api/security/firewall/status` | GET /api/security/firewall/status |
| `GET` | `/api/security/hub` | GET /api/security/hub |
| `POST` | `/api/security/hub/cloudflare-kms/deploy` | POST /api/security/hub/cloudflare-kms/deploy |
| `POST` | `/api/security/hub/init-master-key` | POST /api/security/hub/init-master-key |
| `GET` | `/api/security/hub/master-key/health` | GET /api/security/hub/master-key/health |
| `POST` | `/api/security/hub/recovery-key` | POST /api/security/hub/recovery-key |
| `POST` | `/api/security/secrets/rotate` | POST /api/security/secrets/rotate |
| `GET` | `/api/security/ssh/config` | GET /api/security/ssh/config |

## 6. Примечания по валидации и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релиза требуют файлов `.tar.gz`, `.sha256` и подписи RSA-SHA256 `.sig.json`, подписанной ключом с ID `sgc-novus-modules`, перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения этого модуля:

- `modules/security/docs/legacy/` содержит два исторических файла Markdown на русском языке (исключённых из публичного экспорта в `projects-docs`).
- Запечатывание TPM2 (`tier3_tpm2_hardware_sealing`), упоминаемое в устаревших классах PHP, **не реализовано** в Go-загрузчике `novus-installer`.
