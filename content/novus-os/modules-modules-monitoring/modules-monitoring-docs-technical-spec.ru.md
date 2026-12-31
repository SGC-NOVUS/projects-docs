---
id: module-monitoring-technical-spec
cluster: novus-os
category: modules-modules-monitoring
order: 50
status: active
version: 1.0.0
title: Мониторинг, пробы и публичные страницы статуса — техническая спецификация
description: Проверенный контракт манифеста, владение доменами Go, полный перечень
  файлов, карта конечных точек OpenAPI 3.1 и статус подписей релизов для модуля monitoring.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/technical-spec.md
managed_by: sync_private_docs
---
# Мониторинг, пробы и публичные страницы статуса — техническая спецификация

## 1. Согласованность манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `monitoring` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / ядро** | `operations` / `is_core=false` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Monitoring\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — фактическая среда выполнения Go `1.27`)* |
| **Устанавливается при настройке** | `false` |
| **Слот UI** | Боковая панель (`route: /monitoring`, `icon: activity`, `order: 2`, `label: sidebar.monitoring`) |
| **Зависимости** | Отсутствуют |
| **Артефакты релизов (`releases/monitoring/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Владение в Control-Plane на Go (`panel-core`)

- **Статус:** Активен (Control-Plane на Go)
- **Домены Go:** `internal/domains/monitoring` (9 файлов Go, 19 маршрутов mux) + `internal/domains/runtime` (`phase11_maps.go`: `/api/maps/thumb/`, `/cache/map_thumbs/`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **21 путь**, **21 операция**

## 3. Объявленные разрешения

- `platform.monitoring.read`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (18 файлов)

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

### `src/Frontend/` (3 файла)

- `Monitoring/routes.ts`
- `Monitoring/style.css`
- `Monitoring/views/MonitoringIndex.vue`

### `database/` (0 файлов)

*(отсутствуют)*

### `tests/` (0 файлов)

*(отсутствуют)*

### `src/Agent/` (0 файлов)

*(отсутствуют)*

## 5. Матрица активных конечных точек OpenAPI 3.1

| Метод(ы) | Путь | Описание |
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
| `GET` | `/api/v1/public/monitoring/{page_uuid}` | Получить данные публичной страницы статуса мониторинга |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget.js` | Получить скрипт веб-компонента для встраивания виджета статуса |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/badge.svg` | Сформировать встраиваемый значок статуса мониторинга (SVG) |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/frame` | Сформировать оболочку виджета мониторинга для iframe |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/summary` | Получить сводные данные встраиваемого виджета мониторинга |
| `GET` | `/cache/map_thumbs/{map}` | GET /cache/map_thumbs/{map} |

## 6. Примечания по проверке и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов должны содержать `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 ключом с идентификатором `sgc-novus-modules` перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения этого модуля:

- В `registry/index.json` присутствует устаревший конфликт `slots.sidebar.order: 2` с модулем `ims` (на диске у `ims` задан `1`, а у `monitoring` — `2`).
- Ссылки на InfluxDB в устаревшем PHP-файле `InfluxTelemetryService.php` неактуальны — активный мониторинг на Go хранит данные в PostgreSQL 18.
