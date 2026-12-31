---
id: module-monitoring-architecture
cluster: novus-os
category: modules-modules-monitoring
order: 30
status: active
version: 1.0.0
title: "Моніторинг, перевірки та публічні сторінки статусу — архітектура"
description: "Належність до Go Control-Plane, шлях виконання на агенті, межі даних та примітки щодо середовища виконання для модуля monitoring."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/architecture.md
managed_by: sync_private_docs
---
# Моніторинг, перевірки та публічні сторінки статусу — архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** `internal/domains/monitoring` (9 Go-файлів, 19 маршрутів mux) + `internal/domains/runtime` (`phase11_maps.go`: `/api/maps/thumb/`, `/cache/map_thumbs/`)
- **Застарілий маніфест плагіна PHP (`modules/monitoring/module.json`):** оголошує провайдера `Novus\Modules\Monitoring\ServiceProvider` та `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконується суворо на Go (`novus-panel` / `novus-id`).
- **Слот інтерфейсу:** Бічна панель (`route: /monitoring`, `icon: activity`, `order: 2`, `label: sidebar.monitoring`)
- **Залежності:** Немає

## Примітки щодо архітектури середовища виконання

- Постійно запущений воркер `monitor_tick` у `novus-panel` надсилає перевірки на `novus-agent` через `panel_command_worker` (`monitoring.probe.execute`) або підписані ендпоінти HTTP-перевірок.
- Допустимими типами перевірок є суворо `http`, `tcp`, `ping`, `dns` і `a2s`. Непідтримувані типи (такі як `docker`) повертають `unsupported_kind`.
- Тайм-аути перевірок обмежуються діапазоном `500–30,000 ms`.
- Коли змінна `NOVUS_NETWORK_CYCLE_AGENT_IDS` заповнена, `runNetworkCycles` отримує дельти WAN-трафіку з `novus-agent`.
- Публічні сторінки статусу надають ендпоінти віджетів без автентифікації за шляхом `/api/v1/public/monitoring/{page_uuid}*`.

## Змінні середовища, що впливають на цей модуль

- `NOVUS_NETWORK_CYCLE_AGENT_IDS`
- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` (на агенті, типово `/`)

## Структура дерева вихідного коду (`modules/monitoring/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 18 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 3 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматичних тестів у цьому репозиторії модуля |

## Відомі обмеження

- У `registry/index.json` зберігається застарілий конфлікт `slots.sidebar.order: 2` із модулем `ims` (на диску в `ims` зазначено `1`, а в `monitoring` — `2`).
- Згадки про InfluxDB у застарілому PHP-файлі `InfluxTelemetryService.php` неактуальні — активний моніторинг на Go зберігає дані в PostgreSQL 18.
