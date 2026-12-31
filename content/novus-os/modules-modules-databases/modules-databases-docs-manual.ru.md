---
id: module-databases-manual
cluster: novus-os
category: modules-modules-databases
order: 40
status: active
version: 1.0.0
title: "Базы данных (управление PostgreSQL и MariaDB) — руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы эксплуатации, переменные конфигурации и устранение неполадок для модуля databases."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/manual.md
managed_by: sync_private_docs
translation_status: translated
---
# Базы данных (управление PostgreSQL и MariaDB) — руководство пользователя и оператора

> **Статус:** Активен (Control-Plane Go) · **ID модуля:** `databases` · **Версия:** `1.0.0`

## 1. Обзор

Управляет клиентскими базами данных и базами данных рабочих нагрузок (MariaDB 11.4+ и PostgreSQL 18) на зарегистрированных узлах агентов: CRUD баз данных и пользователей, выдача прав (grants), просмотр таблиц, сброс кэша привилегий, экспорт SQL, предпросмотр и запуск миграций, а также защищённая через mTLS передача артефактов `restore/copy`.

## 2. Требуемые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.database.manage` (`admin`, `global_admin`, `operator`)
- `platform.database.backup.export` (`admin`, `global_admin`)
- `platform.database.backup.restore` (`0042`, `admin`, `global_admin`; критическое)

> **Примечание о заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Строки, объявленные в устаревшем `module.json`

- `platform.databases.read`
- `platform.databases.manage`

Критические операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая повторное подтверждение TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс эксплуатации

1. **Выберите целевой узел:** Откройте **Ресурсы -> Базы данных** и убедитесь, что целевой узел находится в состоянии `online` и сообщает о доступности среды выполнения баз данных.
2. **Создайте базу данных и пользователя:** Сначала создайте базу данных, затем создайте выделенного пользователя с минимальными привилегиями, надёжным случайным паролем и узким ограничением хоста (избегайте подстановочного знака `%`, если он не требуется строго).
3. **Назначьте права доступа:** Предоставьте только те привилегии, которые необходимы приложению, и подтвердите их в представлении **Права (Grants)**.
4. **Выполните экспорт перед изменениями:** Запустите **Экспорт** или создайте план резервного копирования в разделе **Резервные копии** перед изменением схемы или деструктивным удалением.
5. **Восстановление или копирование между узлами:** Используйте **Восстановить / Копировать** только тогда, когда mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`) включён как на панели, так и на агенте; отслеживайте прогресс через `/api/databases/restore/copy/status`.

## 4. Переменные окружения и управление средой выполнения

- `PAYLOAD_DB_HOST` *(необязательно)*
- `PAYLOAD_DB_PORT` *(необязательно)*
- `PAYLOAD_DB_DATABASE` *(необязательно)*
- `PAYLOAD_DB_USERNAME` *(необязательно)*
- `PAYLOAD_DB_PASS_FILE` *(необязательно)*

## 5. Активные эндпоинты Control-Plane (23 пути)

Полные схемы запросов и ответов, а также определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `POST` | `/api/databases/create` | POST /api/databases/create |
| `POST` | `/api/databases/drop` | POST /api/databases/drop |
| `POST` | `/api/databases/export` | Экспорт клиентской схемы MariaDB в локальный артефакт на узле |
| `POST` | `/api/databases/flush-privileges` | POST /api/databases/flush-privileges |
| `POST` | `/api/databases/grant` | POST /api/databases/grant |
| `GET` | `/api/databases/grants` | GET /api/databases/grants |
| `GET` | `/api/databases/list` | Список клиентских баз данных на управляемом узле MariaDB |
| `GET` | `/api/databases/mapping` | GET /api/databases/mapping |
| `POST` | `/api/databases/migration/preview` | POST /api/databases/migration/preview |
| `POST` | `/api/databases/migration/run` | POST /api/databases/migration/run |
| `GET` | `/api/databases/nodes` | Список зарегистрированных узлов для инвентаризации MariaDB |
| `POST` | `/api/databases/restore/copy` | Восстановление экспорта MariaDB в новую схему на выбранном узле |
| `GET` | `/api/databases/restore/copy/status` | Чтение операции восстановления MariaDB вызывающей стороны |
| `POST` | `/api/databases/revoke` | POST /api/databases/revoke |
| `GET` | `/api/databases/tables` | GET /api/databases/tables |
| `GET` | `/api/databases/users` | GET /api/databases/users |
| `POST` | `/api/databases/users/create` | POST /api/databases/users/create |
| `POST` | `/api/databases/users/drop` | POST /api/databases/users/drop |
| `POST` | `/api/databases/users/password` | POST /api/databases/users/password |
| `GET` | `/api/instances/databases` | GET /api/instances/databases |
| `POST` | `/api/instances/databases/create` | POST /api/instances/databases/create |
| `POST` | `/api/instances/databases/delete` | POST /api/instances/databases/delete |
| `POST` | `/api/instances/databases/reset-password` | POST /api/instances/databases/reset-password |

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| `database_restore_transfer_failed` | Убедитесь, что mTLS включён на целевом агенте (`NOVUS_AGENT_GRPC_CLIENT_CA`), проверьте наличие достаточного свободного места на диске и убедитесь, что исходный артефакт существует. |
| 504 Gateway Timeout при крупном restore/copy | Убедитесь, что Nginx применяет `proxy_read_timeout 620s` для `/api/databases/restore/copy`, и отслеживайте `/api/databases/restore/copy/status`. |
| MariaDB недоступна при чистой установке | Ожидаемое поведение в чистых установках только с PostgreSQL, где `PAYLOAD_DB_*` намеренно не заданы. |
| Отказ в доступе для пользователя | Убедитесь, что оператор имеет роль `db_manager` или разрешение `platform.databases.manage` (и выполните пошаговую проверку MFA, если возвращён код `423 step_up_required`). |

## 7. Известные ограничения

- Базы данных Control-Plane (`novus_os`, `novus_id`, `novus_sd`) намеренно заблокированы в пользовательском интерфейсе и API управления базами данных арендаторов.
- Устаревшие файлы PHP в `src/Backend/` заменены реализацией `core-go/internal/domains/databases`.

## 8. Связанные руководства

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/manual/resources/databases.md`
- `panel-core/docs/reference/database-migrations.md`
