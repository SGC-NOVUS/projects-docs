---
id: module-oim-iam-architecture
cluster: novus-os
category: modules-modules-oim-iam
order: 30
status: backend-only-in-modules
version: 1.0.0
title: "Управление доступом OIM / IAM — архитектура"
description: "Принадлежность к Go Control-Plane, путь выполнения на агенте, границы данных и примечания по среде выполнения для модуля oim-iam."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/architecture.md
managed_by: sync_private_docs
---
# Управление доступом OIM / IAM — архитектура

> **Статус:** Активный Go-бэкенд (`iam`) · Только бэкенд в дереве `modules` · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** `internal/domains/iam` (10 Go-файлов, 16 маршрутов mux)
- **Устаревший манифест PHP-плагина (`modules/oim-iam/module.json`):** объявляет провайдер `Novus\Modules\OimIam\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполняется строго на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковое меню (`route: /iam`, `icon: fingerprint`, `order: 11`, `label: sidebar.oim`)
- **Зависимости:** `users` (>=1.0.0)

## Примечания по архитектуре среды выполнения

- Базовая схема предзаполняется миграциями `0004_novus_id_oim_pg18.sql` и `0014_novus_id_iam_vfs_baseline_pg18.sql` (7 предзаполненных системных ролей: `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin`).
- `internal/domains/iam` реализует `oim_cutover.go`, `vfs_path_authorizer.go` и `permission_authorizer.go`.
- CLI-проверка времени выполнения `novus-panel audit-oim-cutover` завершается с кодом `3`, если переключение политик OIM заблокировано.
- Предупреждение: `modules/modules/oim-iam/src/Backend/Modules/SecurityIAM/` — чрезмерно широкий устаревший дамп PHP, который пересекается с маршрутами из `security`, `users`, `profile` и `novus-id`.

## Переменные окружения, влияющие на этот модуль

- Специфических обязательных переменных окружения для модуля нет.

## Состав дерева исходных файлов (`modules/oim-iam/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 42 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 1 | Исходные файлы Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 2 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в этом репозитории модуля |

## Известные оговорки

- `src/Frontend/Oim/style.css` — 49-байтная заглушка с комментарием (в каталоге этого модуля нет компонентов/представлений/маршрутов Vue).
- Устаревший `src/Backend/Modules/SecurityIAM/` дублирует более 85 маршрутов, не относящихся к IAM, из разделов `auth`, `sso`, `security`, `users` и `profile`.
