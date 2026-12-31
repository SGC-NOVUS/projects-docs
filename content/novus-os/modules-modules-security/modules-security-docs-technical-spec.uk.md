---
id: module-security-technical-spec
cluster: novus-os
category: modules-modules-security
order: 50
status: active
version: 1.0.0
title: "Security Hub, автентифікація, міжмережевий екран і майстер-ключ — технічна специфікація"
description: "Підтверджений контракт маніфесту, належність Go-домену, повний перелік файлів, мапа ендпоінтів OpenAPI 3.1 і статус підпису релізу для модуля security."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/technical-spec.md
managed_by: sync_private_docs
translation_status: translated
---
# Security Hub, автентифікація, міжмережевий екран і майстер-ключ — технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `security` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `security` / `is_core=true` |
| **Режим середовища виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Security\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — робоче середовище виконання Go `1.27`)* |
| **Доступний для встановлення під час налаштування** | `false` |
| **Слот UI** | Бічне меню (`route: /security`, `icon: shield-check`, `order: 14`, `label: sidebar.security`) |
| **Залежності** | Немає |
| **Артефакти релізу (`releases/security/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність Control-Plane Go (`panel-core`)

- **Статус:** Активний (Control-Plane Go)
- **Go-домен(и):** `internal/domains/security` (23 Go-файли; 19 `/api/security/*` + 34 `/api/auth/*` + `GET /api/client/account`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **54 шляхи**, **55 операцій**

## 3. Оголошені дозволи

- `platform.security.read`
- `platform.security.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (29 файлів)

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

### `src/Frontend/` (3 файли)

- `Security/routes.ts`
- `Security/style.css`
- `Security/views/SecurityIndex.vue`

### `database/` (0 файлів)

*(немає)*

### `tests/` (0 файлів)

*(немає)*

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Матриця активних ендпоінтів OpenAPI 3.1

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `GET` | `/api/auth/api-keys` | GET /api/auth/api-keys |
| `POST` | `/api/auth/api-keys/delete` | POST /api/auth/api-keys/delete |
| `POST` | `/api/auth/api-keys/generate` | POST /api/auth/api-keys/generate |
| `POST` | `/api/auth/api-keys/revoke` | POST /api/auth/api-keys/revoke |
| `POST` | `/api/auth/login` | Вхід до панелі |
| `GET` | `/api/auth/login/{provider}` | GET /api/auth/login/{provider} |
| `POST` | `/api/auth/logout` | Очищення сесії браузера |
| `GET` | `/api/auth/me` | Отримання користувача поточної сесії |
| `POST` | `/api/auth/mfa/challenge` | POST /api/auth/mfa/challenge |
| `POST` | `/api/auth/mfa/enroll` | POST /api/auth/mfa/enroll |
| `GET` | `/api/auth/mfa/profile` | GET /api/auth/mfa/profile |
| `POST` | `/api/auth/mfa/register` | POST /api/auth/mfa/register |
| `POST` | `/api/auth/mfa/remove` | POST /api/auth/mfa/remove |
| `POST` | `/api/auth/mfa/verify` | POST /api/auth/mfa/verify |
| `POST` | `/api/auth/panel/login` | POST /api/auth/panel/login |
| `GET` | `/api/auth/panel/me` | GET /api/auth/panel/me |
| `POST` | `/api/auth/panel/totp/verify` | POST /api/auth/panel/totp/verify |
| `POST` | `/api/auth/passkeys/list` | Список активних Go passkeys для поточного облікового запису |
| `POST` | `/api/auth/passkeys/login` | Вхід із використанням passkey і TOTP |
| `POST` | `/api/auth/passkeys/login/options` | Початок входу за passkey |
| `POST` | `/api/auth/passkeys/register` | Завершення реєстрації Go passkey |
| `POST` | `/api/auth/passkeys/register/options` | Початок реєстрації Go passkey |
| `POST` | `/api/auth/passkeys/revoke` | Відкликання Go passkey, що належить поточному обліковому запису |
| `POST` | `/api/auth/passkeys/verify` | Перевірка зареєстрованого passkey у поточній сесії |
| `POST` | `/api/auth/passkeys/verify/options` | Початок перевірки passkey для поточної сесії |
| `POST` | `/api/auth/password` | POST /api/auth/password |
| `GET` | `/api/auth/permissions-manifest` | GET /api/auth/permissions-manifest |
| `GET` | `/api/auth/social/callback` | GET /api/auth/social/callback |
| `GET` | `/api/auth/social/providers` | GET /api/auth/social/providers |
| `GET` | `/api/auth/social/redirect` | GET /api/auth/social/redirect |
| `POST` | `/api/auth/social/unlink` | POST /api/auth/social/unlink |
| `GET`, `POST` | `/api/auth/sso/callback` | GET /api/auth/sso/callback |
| `POST` | `/api/auth/sso/mfa` | Завершення локальної перевірки 2FA панелі після callback NOVUS-ID SSO |
| `GET` | `/api/auth/sso/start` | GET /api/auth/sso/start |
| `GET` | `/api/client/account` | Читання облікового запису, привʼязаного до Go API-ключа |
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

## 6. Примітки щодо валідації та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізу потребують файлів `.tar.gz`, `.sha256` і підпису RSA-SHA256 `.sig.json`, підписаного ключем з ID `sgc-novus-modules`, перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження цього модуля:

- `modules/security/docs/legacy/` містить два історичні файли Markdown російською мовою (виключені з публічного експорту в `projects-docs`).
- Запечатування TPM2 (`tier3_tpm2_hardware_sealing`), згадане в застарілих класах PHP, **не реалізовано** в Go-завантажувачі `novus-installer`.
