---
id: panel-core-database-migrations
cluster: novus-os
category: panel-core-panel-core-reference
order: 40
status: active
version: 0.12.1-dev
title: Схема та міграції PostgreSQL 18
description: 'Архітектура трьох баз даних PostgreSQL 18 рівня Control-Plane (novus_os, novus_id, novus_sd), 83 активні міграції (0001-0082), функції SECURITY DEFINER і необов''язкова MariaDB рівня Data-Plane.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/database-migrations.md
managed_by: sync_private_docs
---
# Схема та міграції PostgreSQL 18

NOVUS-OS використовує виключно **PostgreSQL 18** для постійного зберігання даних рівня Control-Plane у **трьох ізольованих базах даних**. SQLite не використовується.

## Бази даних Control-Plane

| База даних | Основний власник / роль | Вміст |
| --- | --- | --- |
| `novus_os` | `novus_panel` | Ноди, інстанси, резервні копії, метадані вебсайтів, планувальник, моніторинг, налаштування, брендинг, стан політик OIM/IAM, стан перенесень |
| `novus_id` | `novus_panel` (міграції) / `novus_id` (виконання) | Користувачі (`NID-*`), ролі (`0014`), сесії, Passkeys, TOTP, клієнти OAuth2, токени, `nomenclature_counters` |
| `novus_sd` | `novus_panel` | Інциденти IMS / Service Desk та архівні записи |

Необов'язковий клієнтський екземпляр **MariaDB 11.4+** (порт `3306`, налаштовується через `PAYLOAD_DB_*`) розміщує користувацькі бази даних для розміщених вебсайтів та ігрових серверів. Для чистих встановлень лише з PostgreSQL змінні `PAYLOAD_DB_*` не потрібні.

## Перелік міграцій (`database/migrations_pg/`)

- **Активних SQL-файлів PostgreSQL 18:** **83** файли з префіксами **`0001`–`0082`**.
  - Розподіл за префіксами: `47` `novus_os`, `23` `novus_id`, `1` `novus_sd` (`0013`), `12` без префікса (`0001`, `0015–0020`, `0024_panel_backup_artifacts`, `0026–0028`, `0051`).
- **Відома аномалія нумерації:** префікс `0024_` трапляється у **двох** файлах:
  - `0024_novus_os_vfs_upload_sessions_pg18.sql`
  - `0024_panel_backup_artifacts_pg18.sql`
  Обидва файли ідемпотентні й безпечно застосовуються скриптом `deploy/migrate-postgres.sh`.
- **Застарілий каталог:** `database/migrations/` містить 46 історичних файлів не для PG18, збережених лише для довідки.

## Запуск міграцій

Скрипт `deploy/migrate-postgres.sh` вимагає **усі три** рядки DSN (`novus_os`, `novus_id`, `novus_sd`) і змінну `NOVUS_PG_MIGRATIONS_DIR`:

```bash
export NOVUS_PG_MIGRATIONS_DIR="/opt/novus-deploy/database/migrations_pg"
# Local PostgreSQL (peer auth as database owner + runtime grants)
MIGRATE_AS_DATABASE_OWNER=1 GRANT_PANEL_RUNTIME=1 bash /opt/novus-deploy/deploy/migrate-postgres.sh
# External PostgreSQL (DSN auth)
MIGRATE_AS_DATABASE_OWNER=0 GRANT_PANEL_RUNTIME=0 bash /opt/novus-deploy/deploy/migrate-postgres.sh
```

Після локальної міграції `novus_id` скрипт `deploy/templates/novus-id-postgres-grants.sql` застосовує права часу виконання за принципом найменших привілеїв для ролі `novus_id`.

> **Примітки щодо наданих дозволів початкового заповнення (`0014`, `0029`, `0042`):** усього створюється **53** дозволи (`50` у `0014` + `2` у `0029` + `1` у `0042`). Роль **`db_manager`** успадковує `viewer` і відпочатку має **нуль прямих призначень у `role_permissions`**; права **`platform.registry.{read,admin}`** (`0029`) також створюються без прямих призначень ролям. За потреби призначте їх явно.

## Функції PostgreSQL із `SECURITY DEFINER`

Щоб зберігати ролі баз даних із мінімальними привілеями без надання прямих прав `INSERT`/`UPDATE`/`DELETE` на чутливі таблиці, три міграції визначають вузькоспеціалізовані функції `SECURITY DEFINER` (із зафіксованим `search_path`):

| Міграція | База даних | Функції | Призначення |
| --- | --- | --- | --- |
| `0062_novus_os_transfer_assignment_guard_pg18.sql` | `novus_os` | 2 функції захисту | Гарантує безпечні інваріанти призначення під час перенесення інстансів |
| `0069_novus_os_transfer_port_reservation_pg18.sql` | `novus_os` | 2 функції резервування | Атомарні перевірки резервування портів під час перенесення |
| `0082_novus_id_oauth_clients_owner_pg18.sql` | `novus_id` | `novus_id_create_owned_oauth_client`, `novus_id_update_owned_oauth_client`, `novus_id_rotate_owned_oauth_client_secret`, `novus_id_delete_owned_oauth_client` | Зберігає для ролі БД `novus_id` доступ **лише на `SELECT`** до `oauth_clients`, водночас підтримуючи застосунки OAuth2 самообслуговування (перевіряє `owner_user_id`, `is_trusted = false`, макс. **10** застосунків на користувача) |
