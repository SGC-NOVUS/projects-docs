---
id: module-monitoring-architecture
cluster: novus-os
category: modules-modules-monitoring
order: 30
status: active
version: 1.0.0
title: "Мониторинг, проверки и публичные страницы статуса — архитектура"
description: "Принадлежность к Go Control-Plane, путь выполнения на агенте, границы данных и примечания по среде выполнения для модуля monitoring."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/architecture.md
managed_by: sync_private_docs
---
# Мониторинг, проверки и публичные страницы статуса — архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** `internal/domains/monitoring` (9 Go-файлов, 19 маршрутов mux) + `internal/domains/runtime` (`phase11_maps.go`: `/api/maps/thumb/`, `/cache/map_thumbs/`)
- **Устаревший манифест плагина PHP (`modules/monitoring/module.json`):** объявляет провайдера `Novus\Modules\Monitoring\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполняется строго на Go (`novus-panel` / `novus-id`).
- **Слот интерфейса:** Боковая панель (`route: /monitoring`, `icon: activity`, `order: 2`, `label: sidebar.monitoring`)
- **Зависимости:** Нет

## Примечания по архитектуре среды выполнения

- Постоянно запущенный воркер `monitor_tick` в `novus-panel` отправляет проверки на `novus-agent` через `panel_command_worker` (`monitoring.probe.execute`) или подписанные эндпоинты HTTP-проверок.
- Допустимыми типами проверок являются строго `http`, `tcp`, `ping`, `dns` и `a2s`. Неподдерживаемые типы (такие как `docker`) возвращают `unsupported_kind`.
- Тайм-ауты проверок ограничиваются диапазоном `500–30,000 ms`.
- Когда переменная `NOVUS_NETWORK_CYCLE_AGENT_IDS` заполнена, `runNetworkCycles` забирает дельты WAN-трафика с `novus-agent`.
- Публичные страницы статуса предоставляют эндпоинты виджетов без аутентификации по пути `/api/v1/public/monitoring/{page_uuid}*`.

## Переменные окружения, влияющие на этот модуль

- `NOVUS_NETWORK_CYCLE_AGENT_IDS`
- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` (на агенте, по умолчанию `/`)

## Структура дерева исходного кода (`modules/monitoring/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 18 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 3 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в этом репозитории модуля |

## Известные ограничения

- В `registry/index.json` сохраняется устаревший конфликт `slots.sidebar.order: 2` с модулем `ims` (на диске у `ims` указан `1`, а у `monitoring` — `2`).
- Упоминания InfluxDB в устаревшем PHP-файле `InfluxTelemetryService.php` устарели — активный мониторинг на Go хранит данные в PostgreSQL 18.
