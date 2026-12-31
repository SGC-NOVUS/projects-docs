---
id: module-ims-architecture
cluster: novus-os
category: modules-modules-ims
order: 30
status: active
version: 1.0.0
title: "IMS (система управления инцидентами) — архитектура"
description: "Принадлежность Go Control-Plane, путь выполнения на агенте, границы данных и примечания к среде выполнения для модуля ims."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/architecture.md
managed_by: sync_private_docs
---
# IMS (система управления инцидентами) — архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** `internal/domains/ims` (6 файлов Go, 11 маршрутов mux)
- **Устаревший манифест PHP-плагина (`modules/ims/module.json`):** объявляет провайдер `Novus\Modules\Ims\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполнения функционирует строго на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковая панель (`route: /ims`, `icon: alert-triangle`, `order: 1`, `label: sidebar.ims`) *(устаревшие данные в реестре: `order: 2`)*
- **Зависимости:** `novus-id` (>=1.0.0)

## Архитектурные заметки о среде выполнения

- Сохраняет записи в выделенной базе данных `novus_sd` PostgreSQL 18 (миграция `0013_novus_sd_setup_surfaces_pg18.sql`).
- Постоянно запущенный фоновый воркер `sd_archiver` внутри `novus-panel` архивирует закрытые записи старше `NOVUS_SD_ARCHIVE_MONTHS`.
- Также предоставляет `POST /api/ims/service-desk/archive` (`ArchiveClosedTickets`), который переносит закрытые записи `sd_tickets` и `sd_ticket_messages` в таблицы `sd_archive_*`, устраняя необходимость в отдельной среде выполнения плагина Service Desk.
- Маршрут UI `/service-desk` в `panel-core` подключается напрямую к Go-домену `ims`.

## Переменные окружения, влияющие на этот модуль

- `NOVUS_SD_ARCHIVE_MONTHS`
- `NOVUS_SD_POSTGRES_DSN`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

## Структура исходного дерева (`modules/ims/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 6 | Устаревшая справочная реализация на PHP |
| `src/Frontend/` | 3 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в этом репозитории модулей |

## Известные оговорки

- Данные в `registry/index.json` устарели для `slots.sidebar.order` (`2` в реестре против `1` на диске).
- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией `core-go/internal/domains/ims`.
