---
id: module-profile-technical-spec
cluster: novus-os
category: modules-modules-profile
order: 50
status: active
version: 1.0.0
title: "Профіль оператора, Passkeys, API-ключі та SSH-ключі — Технічна специфікація"
description: "Перевірений контракт маніфесту, належність до Go-домену, повний перелік файлів, карта кінцевих точок OpenAPI 3.1 та статус підпису релізу для модуля profile."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/technical-spec.md
managed_by: sync_private_docs
---
# Профіль оператора, Passkeys, API-ключі та SSH-ключі — Технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `profile` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `identity` / `is_core=true` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Profile\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — робоче середовище виконується на Go `1.27`)* |
| **Встановлюється під час початкового налаштування** | `false` |
| **Слот інтерфейсу** | Меню користувача (`route: /profile`, `icon: user`, `label: user_menu.profile`) |
| **Залежності** | `users` (>=1.0.0) |
| **Артефакти релізу (`releases/profile/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність до Go Control-Plane (`panel-core`)

- **Статус:** Активний (Go control-plane)
- **Go-домен(и):** `internal/domains/profile` (6 Go-файлів, 18 маршрутів mux) + `internal/domains/security` (допоміжний обробник облікового запису для API-ключів `GET /api/client/account`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **17 шляхів**, **18 операцій**

## 3. Оголошені дозволи

- `platform.profile.read`
- `platform.profile.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (6 файлів)

- `Controllers/ProfileController.php`
- `Controllers/SshKeysController.php`
- `Http/identity_users_profile_http.php`
- `Routes/api_identity_profile_ssh.php`
- `Services/ProfileService.php`
- `Services/SshKeyService.php`

### `src/Frontend/` (8 файлів)

- `Profile/routes.ts`
- `Profile/style.css`
- `Profile/components/useProfile.js`
- `Profile/components/useProfileContext.js`
- `Profile/views/GoAPIKeys.vue`
- `Profile/views/GoPasskeys.vue`
- `Profile/views/ProfileIndex.vue`
- `Profile/views/ProfilePanelFeatureModule.vue`

### `database/` (0 файлів)

*(відсутні)*

### `tests/` (0 файлів)

*(відсутні)*

### `src/Agent/` (0 файлів)

*(відсутні)*

## 5. Матриця активних кінцевих точок OpenAPI 3.1

| Метод(и) | Шлях | Опис |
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

## 6. Примітки щодо перевірки та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Для релізних архівів потрібні файли `.tar.gz`, `.sha256` і `.sig.json` із підписом RSA-SHA256 (ідентифікатор ключа `sgc-novus-modules`) перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження для цього модуля:

- `/api/client/account` належить до зрізу OpenAPI модуля `security` (власник — `security/delivery/http/api_keys.go`), тоді як шляхи SSH-ключів `/api/client/account/ssh-keys*` належать `profile`.
