---
id: module-overview-technical-spec
cluster: novus-os
category: modules-modules-overview
order: 50
status: active
version: 1.0.0
title: "Огляд і системний дашборд — технічна специфікація"
description: "Перевірений контракт маніфеста, належність Go-доменів, повний перелік файлів, карта ендпоінтів OpenAPI 3.1 та статус підпису релізу для модуля overview."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/technical-spec.md
managed_by: sync_private_docs
---
# Огляд і системний дашборд — технічна специфікація

## 1. Відповідність маніфеста та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `overview` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `core` / `is_core=true` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Overview\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — фактичне середовище виконання Go `1.27`)* |
| **Встановлюється під час початкового налаштування** | `false`  |
| **Слот UI** | Бічна панель (`route: /dashboard`, `icon: layout-dashboard`, `order: 0`, `label: sidebar.overview`) |
| **Залежності** | Немає |
| **Артефакти релізу (`releases/overview/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність Go Control-Plane (`panel-core`)

- **Статус:** Активний (Go Control-Plane)
- **Go-домен(и):** `internal/domains/dashboard` (4 файли Go, 3 маршрути mux) + `internal/domains/runtime` (19 маршрутів `/api/dashboard/*`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **22 шляхи**, **22 операції**

## 3. Оголошені дозволи

- `platform.dashboard.read`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (9 файлів)

- `Controllers/DashboardController.php`
- `Providers/system_dashboard_http.php`
- `Providers/system_dashboard_services.php`
- `Routes/api_system_core.php`
- `Services/Dashboard/DashboardNodeContextService.php`
- `Services/Dashboard/DashboardNodesService.php`
- `Services/Dashboard/DashboardSummaryService.php`
- `Services/Dashboard/DashboardTasksFeedService.php`
- `Services/Dashboard/DashboardUpdateCheckService.php`

### `src/Frontend/` (6 файлів)

- `dashboard.js`
- `Overview/routes.ts`
- `Overview/style.css`
- `Overview/stores/overviewStore.ts`
- `Overview/views/DashboardPanelContent.html`
- `Overview/views/OverviewIndex.vue`

### `database/` (0 файлів)

*(немає)*

### `tests/` (0 файлів)

*(немає)*

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Активна матриця ендпоінтів OpenAPI 3.1

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `POST` | `/api/dashboard/agent/clear-cache` | POST /api/dashboard/agent/clear-cache |
| `POST` | `/api/dashboard/agent/process-kill` | POST /api/dashboard/agent/process-kill |
| `POST` | `/api/dashboard/agent/system-reboot` | POST /api/dashboard/agent/system-reboot |
| `POST` | `/api/dashboard/agent/system-repair` | POST /api/dashboard/agent/system-repair |
| `GET` | `/api/dashboard/docker` | GET /api/dashboard/docker |
| `GET` | `/api/dashboard/docker-containers` | GET /api/dashboard/docker-containers |
| `POST` | `/api/dashboard/docker-containers/delete` | POST /api/dashboard/docker-containers/delete |
| `GET` | `/api/dashboard/docker-images` | GET /api/dashboard/docker-images |
| `POST` | `/api/dashboard/docker-images/delete` | POST /api/dashboard/docker-images/delete |
| `GET` | `/api/dashboard/docker-info` | GET /api/dashboard/docker-info |
| `POST` | `/api/dashboard/docker-prune` | POST /api/dashboard/docker-prune |
| `POST` | `/api/dashboard/drop-caches` | POST /api/dashboard/drop-caches |
| `GET` | `/api/dashboard/host` | GET /api/dashboard/host |
| `POST` | `/api/dashboard/install-docker` | POST /api/dashboard/install-docker |
| `GET` | `/api/dashboard/install-docker-status` | GET /api/dashboard/install-docker-status |
| `GET` | `/api/dashboard/node-context` | GET /api/dashboard/node-context |
| `GET` | `/api/dashboard/nodes` | GET /api/dashboard/nodes |
| `GET` | `/api/dashboard/notifications` | Читання завершених подій планувальника та резервного копіювання |
| `GET` | `/api/dashboard/snapshot` | GET /api/dashboard/snapshot |
| `GET` | `/api/dashboard/summary` | GET /api/dashboard/summary |
| `GET` | `/api/dashboard/system/updates` | Перевірка останнього опублікованого релізу Go-панелі |
| `GET` | `/api/dashboard/tasks` | Список активних завдань планувальника та планів резервного копіювання |

## 6. Примітки щодо валідації та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів вимагають наявності `.tar.gz`, `.sha256` та RSA-SHA256 `.sig.json`, підписаних ключем із ID `sgc-novus-modules`, перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі застереження для цього модуля:

- Невідповідність версій між `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`) і файлом `CHANGELOG.md` модуля (`1.1.1`).
- Застарілий PHP-файл маршрутів `src/Backend/Routes/api_system_core.php` містить неробоче посилання на видалений шлях `$projectRoot/app/Modules/SystemCore/Routes/...`.
