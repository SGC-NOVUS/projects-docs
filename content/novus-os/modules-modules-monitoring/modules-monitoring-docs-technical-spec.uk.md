---
id: module-monitoring-technical-spec
cluster: novus-os
category: modules-modules-monitoring
order: 50
status: active
version: 1.0.0
title: Моніторинг, проби та публічні сторінки статусу — технічна специфікація
description: Перевірений контракт маніфесту, володіння доменами Go, повний перелік
  файлів, мапа кінцевих точок OpenAPI 3.1 і статус підписів релізів для модуля monitoring.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/technical-spec.md
managed_by: sync_private_docs
---
# Моніторинг, проби та публічні сторінки статусу — технічна специфікація

## 1. Узгодженість маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `monitoring` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / ядро** | `operations` / `is_core=false` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Monitoring\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — фактичне середовище виконання Go `1.27`)* |
| **Встановлюється під час налаштування** | `false` |
| **Слот UI** | Бічна панель (`route: /monitoring`, `icon: activity`, `order: 2`, `label: sidebar.monitoring`) |
| **Залежності** | Відсутні |
| **Артефакти релізів (`releases/monitoring/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Володіння у Control-Plane на Go (`panel-core`)

- **Статус:** Активний (Control-Plane на Go)
- **Домени Go:** `internal/domains/monitoring` (9 файлів Go, 19 маршрутів mux) + `internal/domains/runtime` (`phase11_maps.go`: `/api/maps/thumb/`, `/cache/map_thumbs/`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **21 шлях**, **21 операція**

## 3. Оголошені дозволи

- `platform.monitoring.read`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (18 файлів)

- `Modules/MonitoringTelemetry/Http/controllers.php`
- `Modules/MonitoringTelemetry/Providers/platform_monitoring.php`
- `Modules/MonitoringTelemetry/Routes/api.php`
- `Modules/MonitoringTelemetry/Services/runtime_services.php`
- `Services/Monitoring/A2sQueryService.php`
- `Services/Monitoring/InfluxTelemetryService.php`
- `Services/Monitoring/MonitoringAutoEnrollmentService.php`
- `Services/Monitoring/MonitoringEntityTargetRegistry.php`
- `Services/Monitoring/MonitoringIncidentAiService.php`
- `Services/Monitoring/MonitoringProbeRunner.php`
- `Services/Monitoring/MonitoringRuntimeStateReducer.php`
- `Services/Monitoring/MonitoringService.php`
- `Services/Monitoring/MonitoringSnapshotCacheService.php`
- `Services/Monitoring/MonitoringStatusReducer.php`
- `Services/Monitoring/PublicStatusPageService.php`
- `Services/System/DemoSandboxService.php`
- `Services/System/HostMonitor.php`
- `Services/System/NginxTempHealthService.php`

### `src/Frontend/` (3 файли)

- `Monitoring/routes.ts`
- `Monitoring/style.css`
- `Monitoring/views/MonitoringIndex.vue`

### `database/` (0 файлів)

*(відсутні)*

### `tests/` (0 файлів)

*(відсутні)*

### `src/Agent/` (0 файлів)

*(відсутні)*

## 5. Матриця активних кінцевих точок OpenAPI 3.1

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `GET` | `/api/maps/thumb/{map}` | GET /api/maps/thumb/{map} |
| `GET` | `/api/monitoring/history` | GET /api/monitoring/history |
| `POST` | `/api/monitoring/probe` | POST /api/monitoring/probe |
| `GET` | `/api/monitoring/public-page/default` | GET /api/monitoring/public-page/default |
| `GET` | `/api/monitoring/status-pages` | GET /api/monitoring/status-pages |
| `POST` | `/api/monitoring/status-pages/incidents/ai-report` | POST /api/monitoring/status-pages/incidents/ai-report |
| `POST` | `/api/monitoring/status-pages/incidents/publish` | POST /api/monitoring/status-pages/incidents/publish |
| `POST` | `/api/monitoring/status-pages/save` | POST /api/monitoring/status-pages/save |
| `GET` | `/api/monitoring/target` | GET /api/monitoring/target |
| `GET` | `/api/monitoring/targets` | GET /api/monitoring/targets |
| `POST` | `/api/monitoring/targets/create` | POST /api/monitoring/targets/create |
| `POST` | `/api/monitoring/targets/delete` | POST /api/monitoring/targets/delete |
| `POST` | `/api/monitoring/targets/update` | POST /api/monitoring/targets/update |
| `GET` | `/api/monitoring/telemetry/series` | GET /api/monitoring/telemetry/series |
| `POST` | `/api/monitoring/tick` | POST /api/monitoring/tick |
| `GET` | `/api/v1/public/monitoring/{page_uuid}` | Отримати дані публічної сторінки статусу моніторингу |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget.js` | Отримати скрипт вебкомпонента для вбудовування віджета статусу |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/badge.svg` | Згенерувати вбудовуваний значок статусу моніторингу (SVG) |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/frame` | Згенерувати оболонку віджета моніторингу для iframe |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/summary` | Отримати зведені дані вбудовуваного віджета моніторингу |
| `GET` | `/cache/map_thumbs/{map}` | GET /cache/map_thumbs/{map} |

## 6. Примітки щодо перевірки та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів повинні містити `.tar.gz`, `.sha256` і `.sig.json` із підписом RSA-SHA256 ключем з ідентифікатором `sgc-novus-modules` перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі застереження для цього модуля:

- У `registry/index.json` є застарілий конфлікт `slots.sidebar.order: 2` із модулем `ims` (на диску `ims` має `1`, а `monitoring` — `2`).
- Посилання на InfluxDB у застарілому PHP-файлі `InfluxTelemetryService.php` неактуальні — активний моніторинг на Go зберігає дані в PostgreSQL 18.
