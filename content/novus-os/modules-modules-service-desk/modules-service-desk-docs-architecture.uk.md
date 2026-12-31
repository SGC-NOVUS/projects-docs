---
id: module-service-desk-architecture
cluster: novus-os
category: modules-modules-service-desk
order: 30
status: stub
version: 1.0.0
title: Service Desk (підтримка користувачів і тікети) — архітектура
description: 'Зона відповідальності Go Control-Plane, шлях виконання на агенті, межі даних і примітки до середовища виконання для модуля service-desk.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/architecture.md
managed_by: sync_private_docs
---
# Service Desk (підтримка користувачів і тікети) — архітектура

> **Статус:** Заглушка (без UI та маршрутів) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** відсутня — усередині `internal/domains/ims` існує лише хук архівації `POST /api/ims/service-desk/archive`
- **Застарілий маніфест плагіна PHP (`modules/service-desk/module.json`):** оголошує постачальника `Novus\Modules\ServiceDesk\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконується строго на Go (`novus-panel` / `novus-id`).
- **Слот UI:** бічна панель (`route: /support`, `icon: life-buoy`, `order: 17`, `label: sidebar.service_desk`) *(у реєстрі застаріло: `order: 1`)*
- **Залежності:** `novus-id` (>=1.0.0)

## Архітектурні примітки середовища виконання

- Каталог `src/Frontend/` повністю порожній (0 файлів).
- `src/Backend/Services/IncidentService.php` делегує `openServerDown`/`resolveServerRecovered` застарілим класам PHP без HTTP-інтерфейсу.
- `database/migrations/0001_novus_control_plane_pg18.sql` є дублікатом міграції `users`.
- У `panel-core` архівація закритих `sd_tickets` обробляється через `POST /api/ims/service-desk/archive` (`internal/domains/ims`).

## Змінні середовища, що впливають на цей модуль

- `NOVUS_SD_ARCHIVE_MONTHS` *(у домені `ims` служби `novus-panel`)*

## Склад дерева вихідного коду (`modules/service-desk/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 1 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 0 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматичних тестів у репозиторії цього модуля |

## Відомі обмеження

- Модуль-заглушка: 0 файлів фронтенду, 0 контролерів, 0 оголошених маршрутів, 0 виділених шляхів OpenAPI (`paths: {}`).
- У `registry/index.json` значення `slots.sidebar.order` застаріле (`1` замість `17` на диску).
