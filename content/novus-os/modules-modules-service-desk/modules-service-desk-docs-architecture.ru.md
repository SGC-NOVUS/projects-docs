---
id: module-service-desk-architecture
cluster: novus-os
category: modules-modules-service-desk
order: 30
status: stub
version: 1.0.0
title: Service Desk (поддержка пользователей и тикеты) — архитектура
description: 'Зона ответственности Go Control-Plane, путь выполнения на агенте, границы данных и примечания к среде выполнения для модуля service-desk.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/architecture.md
managed_by: sync_private_docs
---
# Service Desk (поддержка пользователей и тикеты) — архитектура

> **Статус:** Заглушка (без UI и маршрутов) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** отсутствует — внутри `internal/domains/ims` существует только хук архивации `POST /api/ims/service-desk/archive`
- **Устаревший манифест плагина PHP (`modules/service-desk/module.json`):** объявляет провайдер `Novus\Modules\ServiceDesk\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполняется строго на Go (`novus-panel` / `novus-id`).
- **Слот UI:** боковая панель (`route: /support`, `icon: life-buoy`, `order: 17`, `label: sidebar.service_desk`) *(в реестре устарело: `order: 1`)*
- **Зависимости:** `novus-id` (>=1.0.0)

## Архитектурные примечания среды выполнения

- Каталог `src/Frontend/` полностью пуст (0 файлов).
- `src/Backend/Services/IncidentService.php` делегирует `openServerDown`/`resolveServerRecovered` устаревшим классам PHP без HTTP-интерфейса.
- `database/migrations/0001_novus_control_plane_pg18.sql` является дублирующей копией миграции `users`.
- В `panel-core` архивация закрытых `sd_tickets` обрабатывается через `POST /api/ims/service-desk/archive` (`internal/domains/ims`).

## Переменные окружения, влияющие на этот модуль

- `NOVUS_SD_ARCHIVE_MONTHS` *(в домене `ims` службы `novus-panel`)*

## Состав дерева исходного кода (`modules/service-desk/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 1 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 0 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в репозитории этого модуля |

## Известные ограничения

- Модуль-заглушка: 0 файлов фронтенда, 0 контроллеров, 0 объявленных маршрутов, 0 выделенных путей OpenAPI (`paths: {}`).
- В `registry/index.json` значение `slots.sidebar.order` устарело (`1` вместо `17` на диске).
