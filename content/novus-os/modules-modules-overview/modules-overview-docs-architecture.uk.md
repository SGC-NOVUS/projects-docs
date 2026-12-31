---
id: module-overview-architecture
cluster: novus-os
category: modules-modules-overview
order: 30
status: active
version: 1.0.0
title: "Огляд і системна панель — архітектура"
description: "Володіння Go Control-Plane, шлях виконання агента, межі даних і примітки про середовище виконання для модуля overview."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/architecture.md
managed_by: sync_private_docs
---
# Огляд і системна панель — архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межі володіння

- **Control-Plane (`panel-core`):** `internal/domains/dashboard` (4 файли Go, 3 маршрути mux) + `internal/domains/runtime` (19 маршрутів `/api/dashboard/*`)
- **Застарілий маніфест PHP-плагіна (`modules/overview/module.json`):** оголошує провайдер `Novus\Modules\Overview\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; актуальне середовище виконання працює суто на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічне меню (`route: /dashboard`, `icon: layout-dashboard`, `order: 0`, `label: sidebar.overview`)
- **Залежності:** Відсутні

## Примітки щодо архітектури середовища виконання

- Основні зведені кінцеві точки (`/api/dashboard/{summary,nodes,snapshot}`) розміщено в `internal/domains/dashboard`.
- Дії на хості та потоки телеметрії (`/api/dashboard/{agent/*,docker*,drop-caches,host,install-docker*,node-context,notifications,system/updates,tasks}`) розміщено в `internal/domains/runtime`.
- Віджети панелі керування реального часу всередині оболонки Vue використовують легковагі прив'язки Alpine.js (`DashboardPanelContent.html` / `OverviewIndex.vue`).

## Змінні середовища, що впливають на цей модуль

- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` *(на `novus-agent`, за замовчуванням `/`)*

## Склад дерева вихідних файлів (`modules/overview/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 9 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 6 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хостового агента розміщена в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматизованих тестів у цьому репозиторії модуля |

## Відомі обмеження та застереження

- Невідповідність версій між `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`) і `CHANGELOG.md` модуля (`1.1.1`).
- Застарілий файл маршрутів PHP `src/Backend/Routes/api_system_core.php` є неробочим посиланням на видалений каталог `$projectRoot/app/Modules/SystemCore/Routes/...`.
