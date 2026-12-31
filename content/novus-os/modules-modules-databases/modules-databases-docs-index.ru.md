---
id: module-databases-index
cluster: novus-os
category: modules-modules-databases
order: 10
status: active
version: 1.0.0
title: Базы данных (управление PostgreSQL и MariaDB)
description: 'Управляет клиентскими базами данных и базами рабочих нагрузок (MariaDB 11.4+ и PostgreSQL 18) на зарегистрированных узлах агентов: CRUD баз/пользователей, права, просмотр таблиц, сброс привилегий, SQ...'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/index.md
managed_by: sync_private_docs
---
# Базы данных (управление PostgreSQL и MariaDB)

> **Статус:** Активен (Go Control-Plane) · **ID модуля:** `databases` · **Версия на диске:** `1.0.0` · **Версия в реестре:** `1.0.0`

Управляет клиентскими базами данных и базами рабочих нагрузок (MariaDB 11.4+ и PostgreSQL 18) на зарегистрированных узлах агентов: CRUD баз данных и пользователей, права доступа, просмотр таблиц, сброс привилегий, экспорт SQL, предварительный просмотр и запуск миграций, а также защищенная с помощью mTLS передача артефактов `restore/copy`.

## Ключевые возможности

- Обнаружение узлов с поддержкой баз данных (`/api/databases/nodes`), получение списка баз данных (`/api/databases/list`), просмотр сопоставлений (`/mapping`), таблиц (`/tables`), пользователей (`/users`) и прав (`/grants`).
- Создание и удаление баз данных (`/create`, `/drop`), управление пользователями (`/users/create`, `/users/password`, `/users/drop`), выдача и отзыв привилегий (`/grant`, `/revoke`), а также сброс привилегий (`/flush-privileges`).
- Экспорт дампов SQL (`/api/databases/export`), предварительный просмотр и выполнение миграций схем (`/migration/preview`, `/migration/run`), а также межузловое копирование и восстановление `restore/copy` с опросом статуса (`/restore/copy`, `/restore/copy/status`).
- Управление базами данных в области видимости инстанса (`/api/instances/databases*`: список, создание, удаление, сброс пароля).

## Разделы документации

| Документ | Аудитория | Содержание |
| --- | --- | --- |
| [Публичная сводка](public.en.md) | Все пользователи | Краткий публичный обзор, синхронизированный с порталом документации |
| [Архитектура](architecture.md) | Инженеры / SRE | Зона ответственности Go Control-Plane, транспорт агента, хранение БД и эксплуатационные границы |
| [Руководство пользователя и оператора](manual.md) | Пользователи / операторы / администраторы | Права доступа, пошаговый рабочий процесс, переменные окружения и устранение неполадок |
| [Техническая спецификация](technical-spec.md) | Разработчики / интеграторы | Проверенные метаданные манифеста, перечень исходных файлов, все 23 активных маршрута и статус упаковки |
| [Срез OpenAPI 3.1](openapi.yaml) | Интеграторы | Машиночитаемый контракт (23 пути, 23 операции, извлеченные из `panel-core`) |

## Связанная документация платформы

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/manual/resources/databases.md`
- `panel-core/docs/reference/database-migrations.md`
