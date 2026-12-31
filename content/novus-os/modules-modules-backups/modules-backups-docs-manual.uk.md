---
id: module-backups-manual
cluster: novus-os
category: modules-modules-backups
order: 40
status: active
version: 1.1.0
title: 'Резервні копії, знімки та Restore Drill — посібник користувача та оператора'
description: 'Права доступу, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля backups.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/manual.md
managed_by: sync_private_docs
---
# Резервні копії, знімки та Restore Drill — посібник користувача та оператора

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `backups` · **Версія:** `1.1.0`

## 1. Огляд

Модуль керує знімками томів, резервними копіями вебсайтів і баз даних, планами резервного копіювання за розкладом, очищенням за строком зберігання, зашифрованими шлюзами віддалених хмарних сховищ (локальне сховище та сховища Zero-Knowledge), підписаними посиланнями для завантаження, захистом від видалення (блокування/розблокування) та автоматизованими перевірками відновлення (Restore Drill).

## 2. Необхідні права доступу та зіставлення ролей

### Активні права середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.backup.read`
- `platform.backup.create` (`admin`, `operator`)
- `platform.backup.restore` (безпосередньо у `admin`; успадковується ролями `global_admin`/`system_admin`)

> **Примітка щодо початкового заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.backups.read`
- `platform.backups.manage`

Критичні операції зміни даних можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжої перевірки TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес оператора

1. **Налаштування сховища:** Відкрийте **Ресурси -> Резервні копії -> Сховища**. Переконайтеся, що локальне сховище справне, або додайте віддалене призначення S3/SFTP/хмари та запустіть **Перевірити (Probe)** для підтвердження доступу на читання і запис.
2. **Створення плану резервного копіювання:** Відкрийте **Плани -> Створити план**. Виберіть тип цілі (том екземпляра, вебсайт або база даних), розклад, політику зберігання (у межах `BACKUPS_GLOBAL_RETENTION_DAYS`) та цільове сховище.
3. **Захист еталонного знімка:** Після успішного резервного копіювання увімкніть **Блокування (Lock)** для базових знімків, які мають зберігатися під час очищення за строком зберігання.
4. **Увімкнення Restore Drill:** Активуйте автоматичну перевірку відновлення для промислових планів і переглядайте результати перевірок у поданні Restore Drill (`GoRestoreDrill.vue`).
5. **Завантаження або відновлення:** Згенеруйте тимчасове посилання для завантаження (`/api/backups/instance/download-url`) або запустіть відновлення безпосередньо для цільового екземпляра, вебсайту чи бази даних.

## 4. Змінні середовища та параметри середовища виконання

- `BACKUPS_GLOBAL_RETENTION_DAYS`
- `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY`
- `NOVUS_BACKUP_STORAGE_PROVIDER`
- `NOVUS_BACKUP_STORAGE_BUCKET`

## 5. Активні кінцеві точки Control-Plane (34 шляхи)

Повні схеми запитів і відповідей, а також визначення компонентів наведено в [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `GET` | `/api/backup-plans` | GET /api/backup-plans |
| `POST` | `/api/backup-plans/create` | POST /api/backup-plans/create |
| `POST` | `/api/backup-plans/delete` | POST /api/backup-plans/delete |
| `GET` | `/api/backup-plans/get` | GET /api/backup-plans/get |
| `POST` | `/api/backup-plans/run` | POST /api/backup-plans/run |
| `POST` | `/api/backup-plans/run/queue` | POST /api/backup-plans/run/queue |
| `POST` | `/api/backup-plans/update` | POST /api/backup-plans/update |
| `GET` | `/api/backups` | GET /api/backups |
| `POST` | `/api/backups/artifacts/{artifact_id}/restore-drill` | Перевірка архіву ZK2 з каталогу в ізольованій робочій області |
| `POST`, `GET` | `/api/backups/artifacts/{artifact_id}/webroot-copy` | Відновлення файлів вебсайту в окремому локальному каталозі вузла |
| `POST` | `/api/backups/db` | POST /api/backups/db |
| `POST` | `/api/backups/db/queue` | POST /api/backups/db/queue |
| `POST` | `/api/backups/delete` | POST /api/backups/delete |
| `GET` | `/api/backups/delivery-runs` | Список останніх постійних запусків резервного копіювання |
| `POST` | `/api/backups/dispatch` | POST /api/backups/dispatch |
| `GET` | `/api/backups/download` | GET /api/backups/download |
| `GET`, `POST` | `/api/backups/instance` | GET /api/backups/instance |
| `GET` | `/api/backups/instance/download-url` | GET /api/backups/instance/download-url |
| `POST` | `/api/backups/instance/lock` | POST /api/backups/instance/lock |
| `POST` | `/api/backups/instance/restore` | POST /api/backups/instance/restore |
| `POST` | `/api/backups/instance/unlock` | POST /api/backups/instance/unlock |
| `GET` | `/api/backups/restore-drills/{operation_id}` | Читання операції перевірки ZK2 |
| `POST` | `/api/backups/restore/db` | POST /api/backups/restore/db |
| `POST` | `/api/backups/restore/site` | POST /api/backups/restore/site |
| `POST` | `/api/backups/site` | POST /api/backups/site |
| `POST` | `/api/backups/site/queue` | POST /api/backups/site/queue |
| `GET` | `/api/backups/storages` | GET /api/backups/storages |
| `POST` | `/api/backups/storages/clean` | POST /api/backups/storages/clean |
| `POST` | `/api/backups/storages/create` | POST /api/backups/storages/create |
| `POST` | `/api/backups/storages/delete` | POST /api/backups/storages/delete |
| `POST` | `/api/backups/storages/oauth-init` | POST /api/backups/storages/oauth-init |
| `POST` | `/api/backups/storages/probe` | POST /api/backups/storages/probe |
| `POST` | `/api/backups/storages/ssh-keygen` | POST /api/backups/storages/ssh-keygen |
| `POST` | `/api/backups/storages/update` | POST /api/backups/storages/update |

## 6. Усунення несправностей

| Симптом / Помилка | Вирішення |
| --- | --- |
| Резервне копіювання залишається в черзі / не запускається | Переконайтеся, що `novus-agent` у мережі, а `NOVUS_AGENT_PANEL_URL` і спільний секрет/токен налаштовано так, щоб `panel_command_worker` анонсував `backup.dispatch.durable.v1`. |
| Посилання для завантаження відхилено або прострочено | Перевірте узгодженість `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` між перезапусками та запросіть нове посилання для завантаження. |
| Збій Restore Drill | Перевірте `journalctl -u novus-panel | grep restore_drill_worker`, вільне місце на диску цільового вузла та успішне проходження перевірки сховища (Probe). |
| Політика зберігання не видалила знімок | Перевірте, чи не заблоковано знімок (`instance/lock`); заблоковані знімки навмисно виключаються з `retention_purge`. |

## 7. Відомі особливості та обмеження

- В архіві релізу `releases/backups/1.1.0/` відсутній файл підпису `.sig.json`; повторно підпишіть реліз перед увімкненням `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- У `registry/index.json` досі зазначена версія `1.0.0`, тоді як у `module.json` на диску — `1.1.0`.
- Застарілі PHP-файли в `src/Backend/` замінено реалізацією `panel-core/core-go/internal/domains/backups`.

## 8. Пов’язані посібники

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/operators/databases-and-dr.md`
- `panel-core/docs/reference/background-workers.md`
