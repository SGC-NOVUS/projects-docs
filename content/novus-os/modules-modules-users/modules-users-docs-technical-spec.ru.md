---
id: module-users-technical-spec
cluster: novus-os
category: modules-modules-users
order: 50
status: active
version: 1.0.0
title: "Каталог пользователей и жизненный цикл учётных записей — техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность домена Go, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релиза для модуля users."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/technical-spec.md
managed_by: sync_private_docs
---
# Каталог пользователей и жизненный цикл учётных записей — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `users` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `core` / `is_core=true` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Users\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — актуальная среда выполнения: Go `1.27`)* |
| **Устанавливается при первичной настройке** | `false` |
| **Слот интерфейса** | Боковая панель (`route: /users`, `icon: users`, `order: 10`, `label: sidebar.users`) |
| **Зависимости** | Нет |
| **Артефакты релиза (`releases/users/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Владение на уровне Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go Control-Plane)
- **Домен(ы) Go:** `internal/domains/users` (20 маршрутов mux)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **20 путей**, **20 операций**

## 3. Объявленные разрешения

- `platform.users.read`
- `platform.users.manage`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (4 файла)

- `Controllers/UsersController.php`
- `Models/User.php`
- `Routes/api_users.php`
- `Services/UsersService.php`

### `src/Frontend/` (7 файлов)

- `Users/routes.ts`
- `Users/style.css`
- `Users/components/useUsersAdmin.js`
- `Users/components/useUsersContext.js`
- `Users/components/usersQueryModel.js`
- `Users/views/UsersIndex.vue`
- `Users/views/UsersPanelFeatureModule.vue`

### `database/` (1 файл)

- `migrations/0001_novus_control_plane_pg18.sql`

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Активная матрица эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/users` | GET /api/users |
| `GET` | `/api/users/audit` | GET /api/users/audit |
| `GET` | `/api/users/authenticators` | GET /api/users/authenticators |
| `GET` | `/api/users/chronology` | GET /api/users/chronology |
| `POST` | `/api/users/create` | POST /api/users/create |
| `GET` | `/api/users/get` | GET /api/users/get |
| `GET` | `/api/users/identities` | GET /api/users/identities |
| `POST` | `/api/users/impersonate` | POST /api/users/impersonate |
| `POST` | `/api/users/impersonate/stop` | POST /api/users/impersonate/stop |
| `GET` | `/api/users/orders` | GET /api/users/orders |
| `POST` | `/api/users/orders/approve` | POST /api/users/orders/approve |
| `POST` | `/api/users/orders/create` | POST /api/users/orders/create |
| `POST` | `/api/users/orders/deny` | POST /api/users/orders/deny |
| `POST` | `/api/users/reset-mfa` | POST /api/users/reset-mfa |
| `POST` | `/api/users/reset-totp` | POST /api/users/reset-totp |
| `POST` | `/api/users/role` | POST /api/users/role |
| `POST` | `/api/users/session/revoke` | POST /api/users/session/revoke |
| `GET` | `/api/users/sessions` | GET /api/users/sessions |
| `POST` | `/api/users/sessions/revoke-all` | POST /api/users/sessions/revoke-all |
| `POST` | `/api/users/toggle` | POST /api/users/toggle |

## 6. Примечания по валидации и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия файлов `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 (идентификатор ключа `sgc-novus-modules`) перед выполнением строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения и особенности данного модуля:

- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией в `core-go/internal/domains/users`.
