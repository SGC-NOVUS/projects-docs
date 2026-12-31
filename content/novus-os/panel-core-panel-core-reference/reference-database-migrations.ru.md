---
id: panel-core-database-migrations
cluster: novus-os
category: panel-core-panel-core-reference
order: 40
status: active
version: 0.12.1-dev
title: Схема и миграции PostgreSQL 18
description: 'Архитектура трёх баз данных PostgreSQL 18 уровня Control-Plane (novus_os, novus_id, novus_sd), 83 активных миграции (0001-0082), функции SECURITY DEFINER и опциональная MariaDB уровня Data-Plane.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/database-migrations.md
managed_by: sync_private_docs
---
# Схема и миграции PostgreSQL 18

NOVUS-OS использует исключительно **PostgreSQL 18** для постоянного хранения данных уровня Control-Plane в **трёх изолированных базах данных**. SQLite не используется.

## Базы данных Control-Plane

| База данных | Основной владелец / роль | Содержимое |
| --- | --- | --- |
| `novus_os` | `novus_panel` | Ноды, инстансы, резервные копии, метаданные веб-сайтов, планировщик, мониторинг, настройки, брендинг, состояние политик OIM/IAM, состояние переносов |
| `novus_id` | `novus_panel` (миграции) / `novus_id` (выполнение) | Пользователи (`NID-*`), роли (`0014`), сессии, Passkeys, TOTP, клиенты OAuth2, токены, `nomenclature_counters` |
| `novus_sd` | `novus_panel` | Инциденты IMS / Service Desk и архивные записи |

Необязательный клиентский экземпляр **MariaDB 11.4+** (порт `3306`, настраивается через `PAYLOAD_DB_*`) размещает пользовательские базы данных для размещённых веб-сайтов и игровых серверов. Для чистых установок только с PostgreSQL переменные `PAYLOAD_DB_*` не требуются.

## Перечень миграций (`database/migrations_pg/`)

- **Активных SQL-файлов PostgreSQL 18:** **83** файла с префиксами **`0001`–`0082`**.
  - Разбивка по префиксам: `47` `novus_os`, `23` `novus_id`, `1` `novus_sd` (`0013`), `12` без префикса (`0001`, `0015–0020`, `0024_panel_backup_artifacts`, `0026–0028`, `0051`).
- **Известная аномалия нумерации:** префикс `0024_` встречается у **двух** файлов:
  - `0024_novus_os_vfs_upload_sessions_pg18.sql`
  - `0024_panel_backup_artifacts_pg18.sql`
  Оба файла идемпотентны и безопасно применяются скриптом `deploy/migrate-postgres.sh`.
- **Устаревший каталог:** `database/migrations/` содержит 46 исторических файлов не для PG18, сохранённых только для справки.

## Запуск миграций

Скрипт `deploy/migrate-postgres.sh` требует **все три** строки DSN (`novus_os`, `novus_id`, `novus_sd`) и переменную `NOVUS_PG_MIGRATIONS_DIR`:

```bash
export NOVUS_PG_MIGRATIONS_DIR="/opt/novus-deploy/database/migrations_pg"
# Local PostgreSQL (peer auth as database owner + runtime grants)
MIGRATE_AS_DATABASE_OWNER=1 GRANT_PANEL_RUNTIME=1 bash /opt/novus-deploy/deploy/migrate-postgres.sh
# External PostgreSQL (DSN auth)
MIGRATE_AS_DATABASE_OWNER=0 GRANT_PANEL_RUNTIME=0 bash /opt/novus-deploy/deploy/migrate-postgres.sh
```

После локальной миграции `novus_id` скрипт `deploy/templates/novus-id-postgres-grants.sql` назначает права времени выполнения по принципу наименьших привилегий для роли `novus_id`.

> **Примечания по выданным правам начального заполнения (`0014`, `0029`, `0042`):** всего создаётся **53** разрешения (`50` в `0014` + `2` в `0029` + `1` в `0042`). Роль **`db_manager`** наследует `viewer` и изначально имеет **ноль прямых назначений в `role_permissions`**; права **`platform.registry.{read,admin}`** (`0029`) также создаются без прямых назначений ролям. При необходимости назначьте их явно.

## Функции PostgreSQL с `SECURITY DEFINER`

Чтобы сохранять роли баз данных с минимальными привилегиями без выдачи прямых прав `INSERT`/`UPDATE`/`DELETE` на чувствительные таблицы, три миграции определяют узкоспециализированные функции `SECURITY DEFINER` (с зафиксированным `search_path`):

| Миграция | База данных | Функции | Назначение |
| --- | --- | --- | --- |
| `0062_novus_os_transfer_assignment_guard_pg18.sql` | `novus_os` | 2 функции защиты | Гарантирует безопасные инварианты назначения при переносе инстансов |
| `0069_novus_os_transfer_port_reservation_pg18.sql` | `novus_os` | 2 функции резервирования | Атомарные проверки резервирования портов при переносе |
| `0082_novus_id_oauth_clients_owner_pg18.sql` | `novus_id` | `novus_id_create_owned_oauth_client`, `novus_id_update_owned_oauth_client`, `novus_id_rotate_owned_oauth_client_secret`, `novus_id_delete_owned_oauth_client` | Сохраняет для роли БД `novus_id` доступ **только на `SELECT`** к `oauth_clients`, одновременно поддерживая приложения OAuth2 самообслуживания (проверяет `owner_user_id`, `is_trusted = false`, макс. **10** приложений на пользователя) |
