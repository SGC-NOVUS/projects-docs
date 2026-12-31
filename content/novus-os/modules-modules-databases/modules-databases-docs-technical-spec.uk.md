---
id: module-databases-technical-spec
cluster: novus-os
category: modules-modules-databases
order: 50
status: active
version: 1.0.0
title: "Бази даних (керування PostgreSQL і MariaDB) — Технічна специфікація"
description: "Перевірений контракт маніфесту, належність домену Go, повний перелік файлів, карта ендпоінтів OpenAPI 3.1 та статус підпису релізу для модуля databases."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/technical-spec.md
managed_by: sync_private_docs
---
# Бази даних (керування PostgreSQL і MariaDB) — Технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `databases` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / ядро** | `infrastructure` / `is_core=false` |
| **Режим середовища виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Databases\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — активне середовище виконання: Go `1.27`)* |
| **Встановлення під час первинного налаштування** | `true` (`mariadb-server`, `postgresql-18`) |
| **Слот інтерфейсу** | Бічна панель (`route: /databases`, `icon: database`, `order: 7`, `label: sidebar.databases`) |
| **Залежності** | Немає |
| **Артефакти релізу (`releases/databases/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність у Go Control-Plane (`panel-core`)

- **Статус:** Активний (Go Control-Plane)
- **Домен(и) Go:** `internal/domains/databases` (28 Go-файлів, 19 маршрутів mux) + `internal/domains/runtime` (4 маршрути `/api/instances/databases*`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **23 шляхи**, **23 операції**

## 3. Оголошені дозволи

- `platform.databases.read`
- `platform.databases.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (13 файлів)

- `Controllers/DatabasesController.php`
- `Modules/Databases/Http/controllers.php`
- `Modules/Databases/Providers/database_core.php`
- `Modules/Databases/Providers/platform_databases.php`
- `Modules/Databases/Routes/api.php`
- `Modules/Databases/Services/runtime_services.php`
- `Services/Database/BlindIndexQueryBuilder.php`
- `Services/Database/ConnectionManager.php`
- `Services/Database/DatabaseHelper.php`
- `Services/Database/DatabaseManager.php`
- `Services/Database/DatabaseMigrationService.php`
- `Services/Database/DistributedDatabaseService.php`
- `Services/Database/EncryptsSensitiveData.php`

### `src/Frontend/` (4 файли)

- `Databases/routes.ts`
- `Databases/style.css`
- `Databases/views/DatabasesIndex.vue`
- `Databases/views/GoDatabases.vue`

### `database/` (1 файл)

- `migrations/0011_novus_os_databases_monitoring_runtime_surface_pg18.sql`

### `tests/` (0 файлів)

*(немає)*

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Матриця активних ендпоінтів OpenAPI 3.1

| Метод(и) | Шлях | Підсумок |
| --- | --- | --- |
| `POST` | `/api/databases/create` | POST /api/databases/create |
| `POST` | `/api/databases/drop` | POST /api/databases/drop |
| `POST` | `/api/databases/export` | Експорт клієнтської схеми MariaDB у локальний артефакт на вузлі |
| `POST` | `/api/databases/flush-privileges` | POST /api/databases/flush-privileges |
| `POST` | `/api/databases/grant` | POST /api/databases/grant |
| `GET` | `/api/databases/grants` | GET /api/databases/grants |
| `GET` | `/api/databases/list` | Перелік клієнтських баз даних на керованому вузлі MariaDB |
| `GET` | `/api/databases/mapping` | GET /api/databases/mapping |
| `POST` | `/api/databases/migration/preview` | POST /api/databases/migration/preview |
| `POST` | `/api/databases/migration/run` | POST /api/databases/migration/run |
| `GET` | `/api/databases/nodes` | Перелік зареєстрованих вузлів для інвентаризації MariaDB |
| `POST` | `/api/databases/restore/copy` | Відновлення експорту MariaDB у нову схему на вибраному вузлі |
| `GET` | `/api/databases/restore/copy/status` | Читання стану операції відновлення MariaDB поточного користувача |
| `POST` | `/api/databases/revoke` | POST /api/databases/revoke |
| `GET` | `/api/databases/tables` | GET /api/databases/tables |
| `GET` | `/api/databases/users` | GET /api/databases/users |
| `POST` | `/api/databases/users/create` | POST /api/databases/users/create |
| `POST` | `/api/databases/users/drop` | POST /api/databases/users/drop |
| `POST` | `/api/databases/users/password` | POST /api/databases/users/password |
| `GET` | `/api/instances/databases` | GET /api/instances/databases |
| `POST` | `/api/instances/databases/create` | POST /api/instances/databases/create |
| `POST` | `/api/instances/databases/delete` | POST /api/instances/databases/delete |
| `POST` | `/api/instances/databases/reset-password` | POST /api/instances/databases/reset-password |

## 6. Примітки щодо перевірки та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів потребують `.tar.gz`, `.sha256` та `.sig.json` із підписом RSA-SHA256 та ідентифікатором ключа `sgc-novus-modules` перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі застереження для цього модуля:

- Бази даних Control-Plane (`novus_os`, `novus_id`, `novus_sd`) навмисно заблоковано в UI/API керування базами даних орендарів.
- Застарілі PHP-файли в `src/Backend/` замінено реалізацією в `core-go/internal/domains/databases`.
