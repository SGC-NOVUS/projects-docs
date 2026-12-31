---
id: module-overview-architecture
cluster: novus-os
category: modules-modules-overview
order: 30
status: active
version: 1.0.0
title: "Обзор и системная панель — архитектура"
description: "Владение Go Control-Plane, путь выполнения агента, границы данных и примечания о среде выполнения для модуля overview."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/architecture.md
managed_by: sync_private_docs
---
# Обзор и системная панель — архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Границы владения

- **Control-Plane (`panel-core`):** `internal/domains/dashboard` (4 файла Go, 3 маршрута mux) + `internal/domains/runtime` (19 маршрутов `/api/dashboard/*`)
- **Устаревший манифест PHP-плагина (`modules/overview/module.json`):** объявляет провайдер `Novus\Modules\Overview\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; актуальная среда выполнения работает строго на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковое меню (`route: /dashboard`, `icon: layout-dashboard`, `order: 0`, `label: sidebar.overview`)
- **Зависимости:** Отсутствуют

## Примечания по архитектуре среды выполнения

- Основные сводные эндпоинты (`/api/dashboard/{summary,nodes,snapshot}`) расположены в `internal/domains/dashboard`.
- Действия на хосте и потоки телеметрии (`/api/dashboard/{agent/*,docker*,drop-caches,host,install-docker*,node-context,notifications,system/updates,tasks}`) расположены в `internal/domains/runtime`.
- Виджеты панели управления реального времени внутри оболочки Vue используют легковесные привязки Alpine.js (`DashboardPanelContent.html` / `OverviewIndex.vue`).

## Переменные окружения, влияющие на этот модуль

- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` *(на `novus-agent`, по умолчанию `/`)*

## Состав дерева исходных файлов (`modules/overview/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 9 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 6 | Исходные файлы Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хостового агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в этом репозитории модуля |

## Известные ограничения и особенности

- Несоответствие версий между `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`) и `CHANGELOG.md` модуля (`1.1.1`).
- Устаревший файл маршрутов PHP `src/Backend/Routes/api_system_core.php` является нерабочей ссылкой на удалённый каталог `$projectRoot/app/Modules/SystemCore/Routes/...`.
