---
id: module-databases-architecture
cluster: novus-os
category: modules-modules-databases
order: 30
status: active
version: 1.0.0
title: "Базы данных (управление PostgreSQL и MariaDB) — архитектура"
description: "Принадлежность Go Control-Plane, путь выполнения на агенте, границы данных и замечания о среде выполнения для модуля databases."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/architecture.md
managed_by: sync_private_docs
translation_status: translated
---
# Базы данных (управление PostgreSQL и MariaDB) — архитектура

> **Статус:** Активен (Control-Plane Go) · **Режим среды выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Границы владения

- **Control-Plane (`panel-core`):** `internal/domains/databases` (28 Go-файлов, 19 маршрутов mux) + `internal/domains/runtime` (4 маршрута `/api/instances/databases*`)
- **Устаревший манифест плагина PHP (`modules/databases/module.json`):** объявляет провайдер `Novus\Modules\Databases\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполняется строго на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковое меню (`route: /databases`, `icon: database`, `order: 7`, `label: sidebar.databases`)
- **Зависимости:** Нет

## Замечания по архитектуре среды выполнения

- Строго разделяет базы данных Control-Plane PostgreSQL 18 (`novus_os`, `novus_id`, `novus_sd`) и клиентские базы данных Data-Plane (`PAYLOAD_DB_*` необязательна в чистых установках только с PG).
- Операции записи, экспорт SQL и восстановление артефактов выполняются на целевом хосте через подписанные RPC `ExecuteWebsiteIntent` (`database.*`) агента `novus-agent`.
- Операции `database.artifact.read` и `database.artifact.restore_copy` строго требуют проверенный сертификат узла **mTLS** между `novus-panel` и `novus-agent`.
- Конфигурация обратного прокси Nginx по умолчанию предоставляет таймаут чтения `620s` для `/api/databases/restore/copy`, чтобы поддерживать восстановление крупных баз данных.
- Ограниченный доступ поддерживается через предустановленную роль **`db_manager`** (наследует `viewer`).

## Переменные окружения, влияющие на этот модуль

- `PAYLOAD_DB_HOST` *(необязательно)*
- `PAYLOAD_DB_PORT` *(необязательно)*
- `PAYLOAD_DB_DATABASE` *(необязательно)*
- `PAYLOAD_DB_USERNAME` *(необязательно)*
- `PAYLOAD_DB_PASS_FILE` *(необязательно)*

## Структура дерева исходного кода (`modules/databases/`)

| Слой | Кол-во файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 13 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 4 | Исходные файлы Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хостового агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в этом репозитории модуля |

## Известные ограничения

- Базы данных Control-Plane (`novus_os`, `novus_id`, `novus_sd`) намеренно заблокированы в пользовательском интерфейсе и API управления базами данных арендаторов.
- Устаревшие файлы PHP в `src/Backend/` заменены реализацией `core-go/internal/domains/databases`.
