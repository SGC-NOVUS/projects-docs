---
id: module-oim-iam-architecture
cluster: novus-os
category: modules-modules-oim-iam
order: 30
status: backend-only-in-modules
version: 1.0.0
title: "Керування доступом OIM / IAM — архітектура"
description: "Належність до Go Control-Plane, шлях виконання на агенті, межі даних і примітки щодо середовища виконання для модуля oim-iam."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/architecture.md
managed_by: sync_private_docs
---
# Керування доступом OIM / IAM — архітектура

> **Статус:** Активний Go-бекенд (`iam`) · Лише бекенд у дереві `modules` · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** `internal/domains/iam` (10 Go-файлів, 16 маршрутів mux)
- **Застарілий маніфест PHP-плагіна (`modules/oim-iam/module.json`):** оголошує провайдер `Novus\Modules\OimIam\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконується суворо на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічне меню (`route: /iam`, `icon: fingerprint`, `order: 11`, `label: sidebar.oim`)
- **Залежності:** `users` (>=1.0.0)

## Примітки щодо архітектури середовища виконання

- Базова схема попередньо заповнюється міграціями `0004_novus_id_oim_pg18.sql` і `0014_novus_id_iam_vfs_baseline_pg18.sql` (7 попередньо заповнених системних ролей: `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin`).
- `internal/domains/iam` реалізує `oim_cutover.go`, `vfs_path_authorizer.go` і `permission_authorizer.go`.
- CLI-перевірка часу виконання `novus-panel audit-oim-cutover` завершується з кодом `3`, якщо перемикання політик OIM заблоковано.
- Попередження: `modules/modules/oim-iam/src/Backend/Modules/SecurityIAM/` — надмірно широкий застарілий дамп PHP, що перетинається з маршрутами із `security`, `users`, `profile` і `novus-id`.

## Змінні середовища, що впливають на цей модуль

- Специфічних обов'язкових змінних середовища для модуля немає.

## Склад дерева вихідних файлів (`modules/oim-iam/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 42 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 1 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 2 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматичних тестів у цьому репозиторії модуля |

## Відомі застереження

- `src/Frontend/Oim/style.css` — 49-байтна заглушка з коментарем (у каталозі цього модуля немає компонентів/представлень/маршрутів Vue).
- Застарілий `src/Backend/Modules/SecurityIAM/` дублює понад 85 маршрутів, що не належать до IAM, із розділів `auth`, `sso`, `security`, `users` і `profile`.
