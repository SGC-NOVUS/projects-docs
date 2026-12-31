---
id: module-scheduler-architecture
cluster: novus-os
category: modules-modules-scheduler
order: 30
status: active
version: 1.0.0
title: Планировщик задач и Cron — архитектура
description: Владение Go Control-Plane, путь выполнения на агенте, границы данных и примечания по рантайму для модуля scheduler.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/architecture.md
managed_by: sync_private_docs
---
# Планировщик задач и Cron — архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим рантайма:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница владения

- **Control-Plane (`panel-core`):** `internal/domains/scheduler` (6 Go-файлов, 14 маршрутов mux — точный паритет 14/14 с OpenAPI)
- **Устаревший манифест PHP-плагина (`modules/scheduler/module.json`):** объявляет провайдер `Novus\Modules\Scheduler\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочий рантайм выполняется строго в Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковая панель (`route: /scheduler`, `icon: calendar-clock`, `order: 16`, `label: sidebar.scheduler`)
- **Зависимости:** Нет

## Примечания к проектированию рантайма

- Использует схему таблиц PostgreSQL 18 из `0009_novus_os_scheduler_runtime_surface_pg18.sql`.
- Управляется постоянно запущенным фоновым воркером `automatic_scheduler` в `novus-panel` (проверка лицензии выполняется через `VerifyLicense` при `NOVUS_LICENSE_ENFORCEMENT=on`).
- Отправляет задачи на выполнение целевым узлам через исходящий `panel_command_worker` агента `novus-agent` (`scheduler.task.execute`).

## Переменные окружения, влияющие на этот модуль

- `NOVUS_LICENSE_ENFORCEMENT`
- `NOVUS_AGENT_PANEL_URL` *(на `novus-agent`)*

## Структура дерева исходников (`modules/scheduler/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 6 | Устаревшая эталонная PHP-реализация |
| `src/Frontend/` | 3 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в этом репозитории модулей |

## Известные оговорки

- Устаревшие PHP-файлы в `src/Backend/` заменены пакетом `core-go/internal/domains/scheduler`.
