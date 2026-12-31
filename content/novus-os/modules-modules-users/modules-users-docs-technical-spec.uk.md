---
id: module-users-technical-spec
cluster: novus-os
category: modules-modules-users
order: 50
status: active
version: 1.0.0
title: "Каталог користувачів і життєвий цикл облікових записів — технічна специфікація"
description: "Перевірений контракт маніфесту, належність домену Go, повний перелік файлів, карта ендпоїнтів OpenAPI 3.1 та статус підпису релізу для модуля users."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/technical-spec.md
managed_by: sync_private_docs
---
# Каталог користувачів і життєвий цикл облікових записів — технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `users` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `core` / `is_core=true` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Users\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — чинне середовище виконання: Go `1.27`)* |
| **Доступний для встановлення під час налаштування** | `false` |
| **Слот інтерфейсу** | Бічна панель (`route: /users`, `icon: users`, `order: 10`, `label: sidebar.users`) |
| **Залежності** | Немає |
| **Артефакти релізу (`releases/users/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність до Go Control-Plane (`panel-core`)

- **Статус:** Активний (Go Control-Plane)
- **Домен(и) Go:** `internal/domains/users` (20 маршрутів mux)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **20 шляхів**, **20 операцій**

## 3. Оголошені дозволи

- `platform.users.read`
- `platform.users.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (4 файли)

- `Controllers/UsersController.php`
- `Models/User.php`
- `Routes/api_users.php`
- `Services/UsersService.php`

### `src/Frontend/` (7 файлів)

- `Users/routes.ts`
- `Users/style.css`
- `Users/components/useUsersAdmin.js`
- `Users/components/useUsersContext.js`
- `Users/components/usersQueryModel.js`
- `Users/views/UsersIndex.vue`
- `Users/views/UsersPanelFeatureModule.vue`

### `database/` (1 файл)

- `migrations/0001_novus_control_plane_pg18.sql`

### `tests/` (0 файлів)

*(немає)*

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Активна матриця ендпоїнтів OpenAPI 3.1

| Метод(и) | Шлях | Опис |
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

## 6. Примітки щодо валідації та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів потребують наявності файлів `.tar.gz`, `.sha256` та `.sig.json` із підписом RSA-SHA256 (ідентифікатор ключа `sgc-novus-modules`) перед виконанням суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження та особливості цього модуля:

- Застарілі PHP-файли в `src/Backend/` замінені реалізацією в `core-go/internal/domains/users`.
