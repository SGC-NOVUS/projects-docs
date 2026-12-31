---
id: module-databases-architecture
cluster: novus-os
category: modules-modules-databases
order: 30
status: active
version: 1.0.0
title: "Бази даних (керування PostgreSQL і MariaDB) — архітектура"
description: "Належність Go Control-Plane, шлях виконання на агенті, межі даних і примітки щодо середовища виконання для модуля databases."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/architecture.md
managed_by: sync_private_docs
translation_status: translated
---
# Бази даних (керування PostgreSQL і MariaDB) — архітектура

> **Статус:** Активний (Control-Plane Go) · **Режим середовища виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межі власності

- **Control-Plane (`panel-core`):** `internal/domains/databases` (28 Go-файлів, 19 маршрутів mux) + `internal/domains/runtime` (4 маршрути `/api/instances/databases*`)
- **Застарілий маніфест плагіна PHP (`modules/databases/module.json`):** оголошує провайдер `Novus\Modules\Databases\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконується суворо на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічне меню (`route: /databases`, `icon: database`, `order: 7`, `label: sidebar.databases`)
- **Залежності:** Немає

## Примітки щодо архітектури середовища виконання

- Суворо розділяє бази даних Control-Plane PostgreSQL 18 (`novus_os`, `novus_id`, `novus_sd`) і клієнтські бази даних Data-Plane (`PAYLOAD_DB_*` необовʼязкова в чистих установленнях лише з PG).
- Операції запису, експорт SQL і відновлення артефактів виконуються на цільовому хості через підписані RPC `ExecuteWebsiteIntent` (`database.*`) агента `novus-agent`.
- Операції `database.artifact.read` і `database.artifact.restore_copy` суворо вимагають перевіреного сертифіката вузла **mTLS** між `novus-panel` і `novus-agent`.
- Конфігурація зворотного проксі Nginx за замовчуванням надає таймаут читання `620s` для `/api/databases/restore/copy`, щоб підтримувати відновлення великих баз даних.
- Обмежений доступ підтримується через попередньо визначену роль **`db_manager`** (успадковує `viewer`).

## Змінні середовища, що впливають на цей модуль

- `PAYLOAD_DB_HOST` *(необовʼязково)*
- `PAYLOAD_DB_PORT` *(необовʼязково)*
- `PAYLOAD_DB_DATABASE` *(необовʼязково)*
- `PAYLOAD_DB_USERNAME` *(необовʼязково)*
- `PAYLOAD_DB_PASS_FILE` *(необовʼязково)*

## Структура дерева вихідного коду (`modules/databases/`)

| Шар | К-сть файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 13 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 4 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хостового агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматичних тестів у цьому репозиторії модуля |

## Відомі обмеження

- Бази даних Control-Plane (`novus_os`, `novus_id`, `novus_sd`) навмисно заблоковано в інтерфейсі користувача та API керування базами даних орендарів.
- Застарілі файли PHP у `src/Backend/` замінено реалізацією `core-go/internal/domains/databases`.
