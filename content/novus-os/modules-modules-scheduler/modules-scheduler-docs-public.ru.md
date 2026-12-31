---
id: module-scheduler-public
cluster: novus-os
category: modules-modules-scheduler
order: 20
status: active
version: 1.0.0
title: Планировщик задач и Cron — публичная сводка
description: "Управляет повторяющимися задачами cron и многократно используемыми\
  \ скриптами Script Hub на сопряжённых узлах `novus-agent`, с проверкой/предпросмотром\
  \ выражений cron, ручными запусками, триггерами плановых..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/public.en.md
managed_by: sync_private_docs
---
# Планировщик задач и Cron

- **ID модуля:** `scheduler`
- **Статус:** Активен (Go Control-Plane)
- **Версия:** `1.0.0` (реестр: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 14 путей (14 операций)

## Краткое описание

Управляет повторяющимися задачами cron и многократно используемыми скриптами Script Hub на сопряжённых узлах `novus-agent`, с проверкой и предпросмотром выражений cron, ручными запусками, триггерами наступивших запусков и журналами истории выполнения.

## Возможности

- Просмотр списка задач и поддерживаемых типов задач (`/list`, `/types`), проверка и предпросмотр расписаний cron (`/validate`, `/preview`).
- Добавление, обновление и удаление запланированных заданий (`/add`, `/update`, `/remove`).
- Запуск немедленного или наступившего выполнения (`/run`, `/run-due`) и просмотр истории выполнения (`/history`).
- Управление многократно используемыми скриптами в Script Hub (`/script-hub`, `/script/read`, `/script/save`, `/script/delete`).

## Текущие ограничения и примечания

- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией `core-go/internal/domains/scheduler`.

## Разрешения

- `platform.scheduler.read`
- `platform.scheduler.manage`
