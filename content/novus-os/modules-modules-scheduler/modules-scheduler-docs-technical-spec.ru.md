---
id: module-scheduler-technical-spec
cluster: novus-os
category: modules-modules-scheduler
order: 50
status: active
version: 1.0.0
title: "Планировщик задач и Cron — Техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность к Go-домену, полный реестр файлов, карта конечных точек OpenAPI 3.1 и статус подписи релиза для модуля scheduler."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/technical-spec.md
managed_by: sync_private_docs
---
# Планировщик задач и Cron — Техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `scheduler` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `automation` / `is_core=true` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Scheduler\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — рабочая среда выполняется на Go `1.27`)* |
| **Устанавливается при первичном запуске** | `false` |
| **Слот интерфейса** | Боковая панель (`route: /scheduler`, `icon: calendar-clock`, `order: 16`, `label: sidebar.scheduler`) |
| **Зависимости** | Отсутствуют |
| **Артефакты релиза (`releases/scheduler/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Принадлежность к Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go control-plane)
- **Go-домен(ы):** `internal/domains/scheduler` (6 Go-файлов, 14 маршрутов mux — точное соответствие 14/14 с OpenAPI)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **14 путей**, **14 операций**

## 3. Объявленные разрешения

- `platform.scheduler.read`
- `platform.scheduler.manage`

## 4. Проверенный реестр исходных файлов

### `src/Backend/` (6 файлов)

- `Controllers/SchedulerController.php`
- `Http/scheduler_controllers.php`
- `Providers/platform_scheduler.php`
- `Routes/api_scheduler.php`
- `Services/scheduler_services.php`
- `Services/Scheduler/CronManager.php`

### `src/Frontend/` (3 файла)

- `Scheduler/routes.ts`
- `Scheduler/style.css`
- `Scheduler/views/SchedulerIndex.vue`

### `database/` (1 файл)

- `migrations/0009_novus_os_scheduler_runtime_surface_pg18.sql`

### `tests/` (0 файлов)

*(отсутствуют)*

### `src/Agent/` (0 файлов)

*(отсутствуют)*

## 5. Матрица активных конечных точек OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `POST` | `/api/scheduler/add` | POST /api/scheduler/add |
| `GET` | `/api/scheduler/history` | GET /api/scheduler/history |
| `GET` | `/api/scheduler/list` | GET /api/scheduler/list |
| `POST` | `/api/scheduler/preview` | POST /api/scheduler/preview |
| `POST` | `/api/scheduler/remove` | POST /api/scheduler/remove |
| `POST` | `/api/scheduler/run` | POST /api/scheduler/run |
| `POST` | `/api/scheduler/run-due` | POST /api/scheduler/run-due |
| `GET` | `/api/scheduler/script-hub` | GET /api/scheduler/script-hub |
| `POST` | `/api/scheduler/script/delete` | POST /api/scheduler/script/delete |
| `GET` | `/api/scheduler/script/read` | GET /api/scheduler/script/read |
| `POST` | `/api/scheduler/script/save` | POST /api/scheduler/script/save |
| `GET` | `/api/scheduler/types` | GET /api/scheduler/types |
| `POST` | `/api/scheduler/update` | POST /api/scheduler/update |
| `POST` | `/api/scheduler/validate` | POST /api/scheduler/validate |

## 6. Примечания по проверке и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Для релизных архивов требуются файлы `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 (идентификатор ключа `sgc-novus-modules`) перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения для этого модуля:

- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией `core-go/internal/domains/scheduler`.
