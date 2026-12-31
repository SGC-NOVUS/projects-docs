---
id: module-databases-technical-spec
cluster: novus-os
category: modules-modules-databases
order: 50
status: active
version: 1.0.0
title: "Базы данных (управление PostgreSQL и MariaDB) — Техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность домена Go, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релиза для модуля databases."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/technical-spec.md
managed_by: sync_private_docs
---
# Базы данных (управление PostgreSQL и MariaDB) — Техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `databases` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / ядро** | `infrastructure` / `is_core=false` |
| **Режим среды выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Databases\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — активная среда выполнения: Go `1.27`)* |
| **Установка при первоначальной настройке** | `true` (`mariadb-server`, `postgresql-18`) |
| **Слот интерфейса** | Боковая панель (`route: /databases`, `icon: database`, `order: 7`, `label: sidebar.databases`) |
| **Зависимости** | Нет |
| **Артефакты релиза (`releases/databases/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Владение в Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go Control-Plane)
- **Домен(ы) Go:** `internal/domains/databases` (28 Go-файлов, 19 маршрутов mux) + `internal/domains/runtime` (4 маршрута `/api/instances/databases*`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **23 пути**, **23 операции**

## 3. Объявленные разрешения

- `platform.databases.read`
- `platform.databases.manage`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (13 файлов)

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

### `src/Frontend/` (4 файла)

- `Databases/routes.ts`
- `Databases/style.css`
- `Databases/views/DatabasesIndex.vue`
- `Databases/views/GoDatabases.vue`

### `database/` (1 файл)

- `migrations/0011_novus_os_databases_monitoring_runtime_surface_pg18.sql`

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Матрица активных эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Сводка |
| --- | --- | --- |
| `POST` | `/api/databases/create` | POST /api/databases/create |
| `POST` | `/api/databases/drop` | POST /api/databases/drop |
| `POST` | `/api/databases/export` | Экспорт клиентской схемы MariaDB в локальный артефакт на узле |
| `POST` | `/api/databases/flush-privileges` | POST /api/databases/flush-privileges |
| `POST` | `/api/databases/grant` | POST /api/databases/grant |
| `GET` | `/api/databases/grants` | GET /api/databases/grants |
| `GET` | `/api/databases/list` | Список клиентских баз данных на управляемом узле MariaDB |
| `GET` | `/api/databases/mapping` | GET /api/databases/mapping |
| `POST` | `/api/databases/migration/preview` | POST /api/databases/migration/preview |
| `POST` | `/api/databases/migration/run` | POST /api/databases/migration/run |
| `GET` | `/api/databases/nodes` | Список зарегистрированных узлов для инвентаризации MariaDB |
| `POST` | `/api/databases/restore/copy` | Восстановление экспорта MariaDB в новую схему на выбранном узле |
| `GET` | `/api/databases/restore/copy/status` | Чтение статуса операции восстановления MariaDB вызывающего пользователя |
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

## 6. Примечания по проверке и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 и идентификатором ключа `sgc-novus-modules` перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения для данного модуля:

- Базы данных Control-Plane (`novus_os`, `novus_id`, `novus_sd`) намеренно заблокированы в UI/API управления базами данных арендаторов.
- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией в `core-go/internal/domains/databases`.
