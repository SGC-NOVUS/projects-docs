---
id: module-profile-technical-spec
cluster: novus-os
category: modules-modules-profile
order: 50
status: active
version: 1.0.0
title: "Профиль оператора, Passkeys, API-ключи и SSH-ключи — Техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность к Go-домену, полный реестр файлов, карта конечных точек OpenAPI 3.1 и статус подписи релиза для модуля profile."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/technical-spec.md
managed_by: sync_private_docs
---
# Профиль оператора, Passkeys, API-ключи и SSH-ключи — Техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `profile` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `identity` / `is_core=true` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Profile\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — рабочая среда выполняется на Go `1.27`)* |
| **Устанавливается при первичном запуске** | `false` |
| **Слот интерфейса** | Меню пользователя (`route: /profile`, `icon: user`, `label: user_menu.profile`) |
| **Зависимости** | `users` (>=1.0.0) |
| **Артефакты релиза (`releases/profile/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Принадлежность к Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go control-plane)
- **Go-домен(ы):** `internal/domains/profile` (6 Go-файлов, 18 маршрутов mux) + `internal/domains/security` (вспомогательный обработчик учетной записи для API-ключей `GET /api/client/account`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **17 путей**, **18 операций**

## 3. Объявленные разрешения

- `platform.profile.read`
- `platform.profile.manage`

## 4. Проверенный реестр исходных файлов

### `src/Backend/` (6 файлов)

- `Controllers/ProfileController.php`
- `Controllers/SshKeysController.php`
- `Http/identity_users_profile_http.php`
- `Routes/api_identity_profile_ssh.php`
- `Services/ProfileService.php`
- `Services/SshKeyService.php`

### `src/Frontend/` (8 файлов)

- `Profile/routes.ts`
- `Profile/style.css`
- `Profile/components/useProfile.js`
- `Profile/components/useProfileContext.js`
- `Profile/views/GoAPIKeys.vue`
- `Profile/views/GoPasskeys.vue`
- `Profile/views/ProfileIndex.vue`
- `Profile/views/ProfilePanelFeatureModule.vue`

### `database/` (0 файлов)

*(отсутствуют)*

### `tests/` (0 файлов)

*(отсутствуют)*

### `src/Agent/` (0 файлов)

*(отсутствуют)*

## 5. Матрица активных конечных точек OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET`, `POST` | `/api/client/account/ssh-keys` | GET /api/client/account/ssh-keys |
| `POST` | `/api/client/account/ssh-keys/delete` | POST /api/client/account/ssh-keys/delete |
| `POST` | `/api/client/account/ssh-keys/generate` | POST /api/client/account/ssh-keys/generate |
| `GET` | `/api/profile` | GET /api/profile |
| `POST` | `/api/profile/avatar` | POST /api/profile/avatar |
| `POST` | `/api/profile/avatar/clear` | POST /api/profile/avatar/clear |
| `GET` | `/api/profile/birthday-protocol` | GET /api/profile/birthday-protocol |
| `POST` | `/api/profile/password` | POST /api/profile/password |
| `POST` | `/api/profile/sessions/revoke` | POST /api/profile/sessions/revoke |
| `POST` | `/api/profile/sessions/revoke-others` | POST /api/profile/sessions/revoke-others |
| `POST` | `/api/profile/social/unlink` | POST /api/profile/social/unlink |
| `GET` | `/api/profile/sso/services` | GET /api/profile/sso/services |
| `POST` | `/api/profile/sso/services/revoke` | POST /api/profile/sso/services/revoke |
| `POST` | `/api/profile/steam/api-key` | POST /api/profile/steam/api-key |
| `POST` | `/api/profile/steam/api-key/clear` | POST /api/profile/steam/api-key/clear |
| `POST` | `/api/profile/update` | POST /api/profile/update |
| `POST` | `/api/profile/username` | POST /api/profile/username |

## 6. Примечания по проверке и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Для релизных архивов требуются файлы `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 (идентификатор ключа `sgc-novus-modules`) перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения для этого модуля:

- `/api/client/account` относится к срезу OpenAPI модуля `security` (владелец — `security/delivery/http/api_keys.go`), тогда как пути SSH-ключей `/api/client/account/ssh-keys*` принадлежат `profile`.
