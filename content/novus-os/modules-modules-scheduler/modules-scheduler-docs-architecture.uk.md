---
id: module-scheduler-architecture
cluster: novus-os
category: modules-modules-scheduler
order: 30
status: active
version: 1.0.0
title: Планувальник завдань і Cron — архітектура
description: Володіння Go Control-Plane, шлях виконання на агенті, межі даних і примітки щодо рантайму для модуля scheduler.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/architecture.md
managed_by: sync_private_docs
---
# Планувальник завдань і Cron — архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим рантайму:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа володіння

- **Control-Plane (`panel-core`):** `internal/domains/scheduler` (6 Go-файлів, 14 маршрутів mux — точний паритет 14/14 з OpenAPI)
- **Застарілий маніфест PHP-плагіна (`modules/scheduler/module.json`):** оголошує провайдер `Novus\Modules\Scheduler\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робочий рантайм виконується строго в Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічна панель (`route: /scheduler`, `icon: calendar-clock`, `order: 16`, `label: sidebar.scheduler`)
- **Залежності:** Немає

## Примітки до проєктування рантайму

- Використовує схему таблиць PostgreSQL 18 із `0009_novus_os_scheduler_runtime_surface_pg18.sql`.
- Керується постійно запущеним фоновим воркером `automatic_scheduler` у `novus-panel` (перевірка ліцензії виконується через `VerifyLicense` за `NOVUS_LICENSE_ENFORCEMENT=on`).
- Надсилає завдання на виконання цільовим вузлам через вихідний `panel_command_worker` агента `novus-agent` (`scheduler.task.execute`).

## Змінні середовища, що впливають на цей модуль

- `NOVUS_LICENSE_ENFORCEMENT`
- `NOVUS_AGENT_PANEL_URL` *(на `novus-agent`)*

## Структура дерева вихідного коду (`modules/scheduler/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 6 | Застаріла еталонна PHP-реалізація |
| `src/Frontend/` | 3 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматизованих тестів у цьому репозиторії модулів |

## Відомі застереження

- Застарілі PHP-файли в `src/Backend/` замінено пакетом `core-go/internal/domains/scheduler`.
