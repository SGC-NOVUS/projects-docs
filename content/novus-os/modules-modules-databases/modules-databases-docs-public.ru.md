---
id: module-databases-public
cluster: novus-os
category: modules-modules-databases
order: 20
status: active
version: 1.0.0
title: Базы данных (управление PostgreSQL и MariaDB) — Публичная сводка
description: 'Управляет клиентскими и рабочими базами данных (MariaDB 11.4+ и PostgreSQL
  18) на зарегистрированных узлах агентов: CRUD баз данных и пользователей, выдача
  прав, просмотр таблиц, сброс привилегий, экспорт SQL...'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/public.en.md
managed_by: sync_private_docs
---
# Базы данных (управление PostgreSQL и MariaDB)

- **ID модуля:** `databases`
- **Статус:** Активен (Go control-plane)
- **Версия:** `1.0.0` (в реестре: `1.0.0`)
- **Режим среды выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 23 пути (23 операции)

## Сводка

Управляет клиентскими и рабочими базами данных (MariaDB 11.4+ и PostgreSQL 18) на зарегистрированных узлах агентов: CRUD баз данных и пользователей, выдача прав, просмотр таблиц, сброс привилегий, экспорт SQL, предпросмотр/выполнение миграций и защищённая с помощью mTLS передача артефактов `restore/copy`.

## Возможности

- Обнаружение узлов с поддержкой баз данных (`/api/databases/nodes`), просмотр списка баз данных (`/api/databases/list`), привязок (`/mapping`), таблиц (`/tables`), пользователей (`/users`) и прав (`/grants`).
- Создание и удаление баз данных (`/create`, `/drop`), управление пользователями (`/users/create`, `/users/password`, `/users/drop`), выдача и отзыв привилегий (`/grant`, `/revoke`) и сброс кэша привилегий (`/flush-privileges`).
- Экспорт SQL-дампов (`/api/databases/export`), предпросмотр и выполнение миграций схем (`/migration/preview`, `/migration/run`), а также межузловое копирование и восстановление `restore/copy` с опросом статуса (`/restore/copy`, `/restore/copy/status`).
- Управление базами данных на уровне экземпляров (`/api/instances/databases*`: список, создание, удаление, сброс пароля).

## Текущие ограничения и примечания

- Базы данных Control-Plane (`novus_os`, `novus_id`, `novus_sd`) намеренно заблокированы в интерфейсе и API управления клиентскими базами данных.
- Устаревшие PHP-файлы в `src/Backend/` заменены на `core-go/internal/domains/databases`.

## Разрешения

- `platform.databases.read`
- `platform.databases.manage`
