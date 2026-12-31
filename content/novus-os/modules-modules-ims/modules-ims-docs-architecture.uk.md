---
id: module-ims-architecture
cluster: novus-os
category: modules-modules-ims
order: 30
status: active
version: 1.0.0
title: "IMS (система керування інцидентами) — архітектура"
description: "Належність Go Control-Plane, шлях виконання на агенті, межі даних та примітки до середовища виконання для модуля ims."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/architecture.md
managed_by: sync_private_docs
---
# IMS (система керування інцидентами) — архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** `internal/domains/ims` (6 файлів Go, 11 маршрутів mux)
- **Застарілий маніфест PHP-плагіна (`modules/ims/module.json`):** оголошує провайдер `Novus\Modules\Ims\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконання функціонує суворо на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічна панель (`route: /ims`, `icon: alert-triangle`, `order: 1`, `label: sidebar.ims`) *(застарілі дані в реєстрі: `order: 2`)*
- **Залежності:** `novus-id` (>=1.0.0)

## Архітектурні примітки щодо середовища виконання

- Зберігає записи у виділеній базі даних `novus_sd` PostgreSQL 18 (міграція `0013_novus_sd_setup_surfaces_pg18.sql`).
- Постійно запущений фоновий воркер `sd_archiver` усередині `novus-panel` архівує закриті записи, старші за `NOVUS_SD_ARCHIVE_MONTHS`.
- Також надає `POST /api/ims/service-desk/archive` (`ArchiveClosedTickets`), що переносить закриті записи `sd_tickets` і `sd_ticket_messages` до таблиць `sd_archive_*`, усуваючи потребу в окремому середовищі виконання плагіна Service Desk.
- Маршрут UI `/service-desk` у `panel-core` підключається напряму до Go-домену `ims`.

## Змінні середовища, що впливають на цей модуль

- `NOVUS_SD_ARCHIVE_MONTHS`
- `NOVUS_SD_POSTGRES_DSN`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

## Структура вихідного дерева (`modules/ims/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 6 | Застаріла довідкова реалізація на PHP |
| `src/Frontend/` | 3 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматичних тестів у цьому репозиторії модулів |

## Відомі застереження

- Дані в `registry/index.json` застарілі для `slots.sidebar.order` (`2` у реєстрі проти `1` на диску).
- Застарілі PHP-файли в `src/Backend/` замінено реалізацією `core-go/internal/domains/ims`.
