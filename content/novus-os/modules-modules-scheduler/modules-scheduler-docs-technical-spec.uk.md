---
id: module-scheduler-technical-spec
cluster: novus-os
category: modules-modules-scheduler
order: 50
status: active
version: 1.0.0
title: "Планувальник завдань і Cron — Технічна специфікація"
description: "Перевірений контракт маніфесту, належність до Go-домену, повний перелік файлів, карта кінцевих точок OpenAPI 3.1 та статус підпису релізу для модуля scheduler."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/technical-spec.md
managed_by: sync_private_docs
---
# Планувальник завдань і Cron — Технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `scheduler` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `automation` / `is_core=true` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Scheduler\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — робоче середовище виконується на Go `1.27`)* |
| **Встановлюється під час початкового налаштування** | `false` |
| **Слот інтерфейсу** | Бічна панель (`route: /scheduler`, `icon: calendar-clock`, `order: 16`, `label: sidebar.scheduler`) |
| **Залежності** | Відсутні |
| **Артефакти релізу (`releases/scheduler/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність до Go Control-Plane (`panel-core`)

- **Статус:** Активний (Go control-plane)
- **Go-домен(и):** `internal/domains/scheduler` (6 Go-файлів, 14 маршрутів mux — точна відповідність 14/14 з OpenAPI)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **14 шляхів**, **14 операцій**

## 3. Оголошені дозволи

- `platform.scheduler.read`
- `platform.scheduler.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (6 файлів)

- `Controllers/SchedulerController.php`
- `Http/scheduler_controllers.php`
- `Providers/platform_scheduler.php`
- `Routes/api_scheduler.php`
- `Services/scheduler_services.php`
- `Services/Scheduler/CronManager.php`

### `src/Frontend/` (3 файли)

- `Scheduler/routes.ts`
- `Scheduler/style.css`
- `Scheduler/views/SchedulerIndex.vue`

### `database/` (1 файл)

- `migrations/0009_novus_os_scheduler_runtime_surface_pg18.sql`

### `tests/` (0 файлів)

*(відсутні)*

### `src/Agent/` (0 файлів)

*(відсутні)*

## 5. Матриця активних кінцевих точок OpenAPI 3.1

| Метод(и) | Шлях | Опис |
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

## 6. Примітки щодо перевірки та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Для релізних архівів потрібні файли `.tar.gz`, `.sha256` і `.sig.json` із підписом RSA-SHA256 (ідентифікатор ключа `sgc-novus-modules`) перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження для цього модуля:

- Застарілі PHP-файли в `src/Backend/` замінено реалізацією `core-go/internal/domains/scheduler`.
