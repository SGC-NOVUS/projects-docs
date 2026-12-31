---
id: module-overview-technical-spec
cluster: novus-os
category: modules-modules-overview
order: 50
status: active
version: 1.0.0
title: "Обзор и системный дашборд — техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность Go-доменов, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релиза для модуля overview."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/technical-spec.md
managed_by: sync_private_docs
---
# Обзор и системный дашборд — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `overview` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `core` / `is_core=true` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Overview\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — фактическая среда выполнения Go `1.27`)* |
| **Устанавливается при начальной настройке** | `false`  |
| **Слот UI** | Боковая панель (`route: /dashboard`, `icon: layout-dashboard`, `order: 0`, `label: sidebar.overview`) |
| **Зависимости** | Нет |
| **Артефакты релиза (`releases/overview/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Принадлежность Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go Control-Plane)
- **Go-домен(ы):** `internal/domains/dashboard` (4 файла Go, 3 маршрута mux) + `internal/domains/runtime` (19 маршрутов `/api/dashboard/*`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **22 пути**, **22 операции**

## 3. Объявленные разрешения

- `platform.dashboard.read`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (9 файлов)

- `Controllers/DashboardController.php`
- `Providers/system_dashboard_http.php`
- `Providers/system_dashboard_services.php`
- `Routes/api_system_core.php`
- `Services/Dashboard/DashboardNodeContextService.php`
- `Services/Dashboard/DashboardNodesService.php`
- `Services/Dashboard/DashboardSummaryService.php`
- `Services/Dashboard/DashboardTasksFeedService.php`
- `Services/Dashboard/DashboardUpdateCheckService.php`

### `src/Frontend/` (6 файлов)

- `dashboard.js`
- `Overview/routes.ts`
- `Overview/style.css`
- `Overview/stores/overviewStore.ts`
- `Overview/views/DashboardPanelContent.html`
- `Overview/views/OverviewIndex.vue`

### `database/` (0 файлов)

*(нет)*

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Активная матрица эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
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
| `GET` | `/api/dashboard/notifications` | Чтение завершённых событий планировщика и резервного копирования |
| `GET` | `/api/dashboard/snapshot` | GET /api/dashboard/snapshot |
| `GET` | `/api/dashboard/summary` | GET /api/dashboard/summary |
| `GET` | `/api/dashboard/system/updates` | Проверка последнего опубликованного релиза Go-панели |
| `GET` | `/api/dashboard/tasks` | Список активных задач планировщика и планов резервного копирования |

## 6. Примечания по валидации и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия `.tar.gz`, `.sha256` и RSA-SHA256 `.sig.json`, подписанных ключом с ID `sgc-novus-modules`, перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные оговорки для этого модуля:

- Несоответствие версий между `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`) и файлом `CHANGELOG.md` модуля (`1.1.1`).
- Устаревший PHP-файл маршрутов `src/Backend/Routes/api_system_core.php` содержит нерабочую ссылку на удалённый путь `$projectRoot/app/Modules/SystemCore/Routes/...`.
