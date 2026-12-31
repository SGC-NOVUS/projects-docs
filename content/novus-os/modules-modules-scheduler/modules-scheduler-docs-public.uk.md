---
id: module-scheduler-public
cluster: novus-os
category: modules-modules-scheduler
order: 20
status: active
version: 1.0.0
title: Планувальник задач і Cron — публічне зведення
description: "Керує повторюваними задачами cron і багаторазовими скриптами Script\
  \ Hub на спарованих вузлах `novus-agent`, із перевіркою/попереднім переглядом виразів\
  \ cron, ручними запусками, тригерами планових..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/public.en.md
managed_by: sync_private_docs
---
# Планувальник задач і Cron

- **ID модуля:** `scheduler`
- **Статус:** Активний (Go Control-Plane)
- **Версія:** `1.0.0` (реєстр: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 14 шляхів (14 операцій)

## Стислий опис

Керує повторюваними задачами cron і багаторазовими скриптами Script Hub на спарованих вузлах `novus-agent`, із перевіркою та попереднім переглядом виразів cron, ручними запусками, тригерами запусків за розкладом і журналами історії виконання.

## Можливості

- Перегляд списку задач і підтримуваних типів задач (`/list`, `/types`), перевірка та попередній перегляд розкладів cron (`/validate`, `/preview`).
- Додавання, оновлення та видалення запланованих завдань (`/add`, `/update`, `/remove`).
- Запуск негайного або планового виконання (`/run`, `/run-due`) і перегляд історії виконання (`/history`).
- Керування багаторазовими скриптами в Script Hub (`/script-hub`, `/script/read`, `/script/save`, `/script/delete`).

## Поточні обмеження та примітки

- Застарілі PHP-файли в `src/Backend/` замінено реалізацією `core-go/internal/domains/scheduler`.

## Дозволи

- `platform.scheduler.read`
- `platform.scheduler.manage`
