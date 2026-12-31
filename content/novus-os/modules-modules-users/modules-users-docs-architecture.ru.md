---
id: module-users-architecture
cluster: novus-os
category: modules-modules-users
order: 30
status: active
version: 1.0.0
title: "Каталог пользователей и жизненный цикл учетных записей — Архитектура"
description: "Принадлежность к Go control-plane, путь выполнения через агента, границы данных и замечания по среде выполнения для модуля users."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/architecture.md
managed_by: sync_private_docs
---
# Каталог пользователей и жизненный цикл учетных записей — Архитектура

> **Статус:** Активен (Go control-plane) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница владения

- **Control-plane (`panel-core`):** `internal/domains/users` (20 маршрутов mux)
- **Устаревший манифест PHP-плагина (`modules/users/module.json`):** указывает провайдер `Novus\Modules\Users\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполняется строго на Go (`novus-panel` / `novus-id`).
- **Слот интерфейса:** Боковая панель (`route: /users`, `icon: users`, `order: 10`, `label: sidebar.users`)
- **Зависимости:** Отсутствуют

## Особенности архитектуры среды выполнения

- Внутренние первичные ключи используют **UUIDv7** (`nid_id`), тогда как внешние идентификаторы пользователей используют монотонную номенклатуру **`NID-`** (`NID-0000000` зарезервирован для первого `global_admin`).
- Авторитетные таблицы находятся в PostgreSQL 18 `novus_id` (миграции `0001`, `0003`, `0014`).
- Учитывайте **7 предустановленных ролей**: `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin` (системных ролей `reseller`, `manager`, `support` или `client` не существует).
- Учетные записи с ролью `system_admin` строго требуют предварительно зарегистрированного WebAuthn Passkey (иначе возвращается `identity_mfa_unavailable`).

## Переменные окружения, влияющие на модуль

- Специфичные для модуля обязательные переменные окружения отсутствуют.

## Структура дерева исходного кода (`modules/users/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 4 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 7 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хостового агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в репозитории этого модуля |

## Известные ограничения

- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией `core-go/internal/domains/users`.
