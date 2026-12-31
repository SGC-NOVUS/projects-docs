---
id: module-databases-manual
cluster: novus-os
category: modules-modules-databases
order: 40
status: active
version: 1.0.0
title: "Бази даних (керування PostgreSQL і MariaDB) — посібник користувача та оператора"
description: "Дозволи, покрокові робочі процеси експлуатації, змінні конфігурації та усунення несправностей для модуля databases."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/manual.md
managed_by: sync_private_docs
translation_status: translated
---
# Бази даних (керування PostgreSQL і MariaDB) — посібник користувача та оператора

> **Статус:** Активний (Control-Plane Go) · **ID модуля:** `databases` · **Версія:** `1.0.0`

## 1. Огляд

Керує клієнтськими базами даних і базами даних робочих навантажень (MariaDB 11.4+ і PostgreSQL 18) на зареєстрованих вузлах агентів: CRUD баз даних і користувачів, надання прав (grants), перегляд таблиць, скидання кешу привілеїв, експорт SQL, попередній перегляд і запуск міграцій, а також захищене через mTLS передавання артефактів `restore/copy`.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.database.manage` (`admin`, `global_admin`, `operator`)
- `platform.database.backup.export` (`admin`, `global_admin`)
- `platform.database.backup.restore` (`0042`, `admin`, `global_admin`; критичний)

> **Примітка щодо заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Рядки, оголошені в застарілому `module.json`

- `platform.databases.read`
- `platform.databases.manage`

Критичні операції зміни можуть повертати HTTP **`423 step_up_required`**, запитуючи повторне підтвердження TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес експлуатації

1. **Виберіть цільовий вузол:** Відкрийте **Ресурси -> Бази даних** і переконайтеся, що цільовий вузол перебуває у стані `online` та повідомляє про доступність середовища виконання баз даних.
2. **Створіть базу даних і користувача:** Спочатку створіть базу даних, потім створіть виділеного користувача з мінімальними привілеями, надійним випадковим паролем і вузьким обмеженням хоста (уникайте символу підстановки `%`, якщо це не є суворо необхідним).
3. **Призначте права доступу:** Надайте лише ті привілеї, які потрібні застосунку, і підтвердьте їх у поданні **Права (Grants)**.
4. **Виконайте експорт перед змінами:** Запустіть **Експорт** або створіть план резервного копіювання в розділі **Резервні копії** перед зміною схеми або деструктивним видаленням.
5. **Відновлення або копіювання між вузлами:** Використовуйте **Відновити / Копіювати** лише тоді, коли mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`) увімкнено як на панелі, так і на агенті; відстежуйте прогрес через `/api/databases/restore/copy/status`.

## 4. Змінні середовища та керування середовищем виконання

- `PAYLOAD_DB_HOST` *(необовʼязково)*
- `PAYLOAD_DB_PORT` *(необовʼязково)*
- `PAYLOAD_DB_DATABASE` *(необовʼязково)*
- `PAYLOAD_DB_USERNAME` *(необовʼязково)*
- `PAYLOAD_DB_PASS_FILE` *(необовʼязково)*

## 5. Активні ендпоінти Control-Plane (23 шляхи)

Повні схеми запитів і відповідей, а також визначення компонентів див. у [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `POST` | `/api/databases/create` | POST /api/databases/create |
| `POST` | `/api/databases/drop` | POST /api/databases/drop |
| `POST` | `/api/databases/export` | Експорт клієнтської схеми MariaDB у локальний артефакт на вузлі |
| `POST` | `/api/databases/flush-privileges` | POST /api/databases/flush-privileges |
| `POST` | `/api/databases/grant` | POST /api/databases/grant |
| `GET` | `/api/databases/grants` | GET /api/databases/grants |
| `GET` | `/api/databases/list` | Список клієнтських баз даних на керованому вузлі MariaDB |
| `GET` | `/api/databases/mapping` | GET /api/databases/mapping |
| `POST` | `/api/databases/migration/preview` | POST /api/databases/migration/preview |
| `POST` | `/api/databases/migration/run` | POST /api/databases/migration/run |
| `GET` | `/api/databases/nodes` | Список зареєстрованих вузлів для інвентаризації MariaDB |
| `POST` | `/api/databases/restore/copy` | Відновлення експорту MariaDB у нову схему на вибраному вузлі |
| `GET` | `/api/databases/restore/copy/status` | Читання операції відновлення MariaDB сторони виклику |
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

## 6. Усунення несправностей

| Симптом / Помилка | Рішення |
| --- | --- |
| `database_restore_transfer_failed` | Переконайтеся, що mTLS увімкнено на цільовому агенті (`NOVUS_AGENT_GRPC_CLIENT_CA`), перевірте наявність достатнього вільного місця на диску та переконайтеся, що вихідний артефакт існує. |
| 504 Gateway Timeout під час великого restore/copy | Переконайтеся, що Nginx застосовує `proxy_read_timeout 620s` для `/api/databases/restore/copy`, і відстежуйте `/api/databases/restore/copy/status`. |
| MariaDB недоступна під час чистого встановлення | Очікувана поведінка в чистих установленнях лише з PostgreSQL, де `PAYLOAD_DB_*` навмисно не задано. |
| Відмова в доступі для користувача | Переконайтеся, що оператор має роль `db_manager` або дозвіл `platform.databases.manage` (і виконайте покрокову перевірку MFA, якщо повертається код `423 step_up_required`). |

## 7. Відомі обмеження

- Бази даних Control-Plane (`novus_os`, `novus_id`, `novus_sd`) навмисно заблоковано в інтерфейсі користувача та API керування базами даних орендарів.
- Застарілі файли PHP у `src/Backend/` замінено реалізацією `core-go/internal/domains/databases`.

## 8. Повʼязані посібники

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/manual/resources/databases.md`
- `panel-core/docs/reference/database-migrations.md`
