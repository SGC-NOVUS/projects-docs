---
id: user-resources-workflows
cluster: novus-os
category: panel-core-panel-core-manual
order: 60
status: active
version: 0.12.1-dev
title: "Ресурсы: базы данных, файлы и резервные копии"
description: "Подробное руководство по разделам «Базы данных» (/databases + GoDatabases.vue), «Файлы» VFS и облачному проводнику (/files), SFTP (:2022) и «Резервные копии» (/backups + 10 модальных окон + Rclone Crypt Zero-Knowledge + GoRestoreDrill.vue)."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/resources-workflows.md
managed_by: sync_private_docs
---
# Ресурсы: базы данных, файлы и резервные копии

Охватывает группу бокового меню **Resources**: **Databases (`/databases`)**, **Files (`/files`)** и **Backups (`/backups`)**.

---

## 1. Базы данных (`/databases`, `DatabasesIndex.vue` + `GoDatabases.vue`)

Хранилища PostgreSQL 18 плоскости Control-Plane (`novus_os`, `novus_id`, `novus_sd`) **строго изолированы** и никогда не открываются как целевые БД арендаторов. Пользовательские базы данных работают на опциональной MariaDB 11.4+ (`PAYLOAD_DB_*`) или локальных СУБД узла, управляемых через подписанные интенты `novus-agent` (`database.*`).

### Основные вкладки и модальные окна (`DatabasesIndex.vue`)
- **Вкладки:** `databases` · `users`.
- **Модальные окна:**
  - `databases-create-db` — **`name`** (обязательно), `charset`, `collation` (`POST /api/databases/create`)
  - `databases-user-modal` — **`user`** (обязательно), `host`, `password` (`/users/create`, `/users/password`, `/users/drop`)
  - `databases-grants-modal` — назначение/отзыв привилегий на уровне БД и сброс привилегий (`/flush-privileges`)
  - `databases-tables-drawer` — просмотр таблиц только для чтения
- **Предварительное условие по узлу:** необходимо выбрать непустой `nodeAgentId` (`GET /api/databases/nodes`).

### Панель операций среды выполнения Go (`GoDatabases.vue`, `<details data-panel-operations>`)
Встроена в Go-сборку для **проверенного по mTLS восстановления/копирования и экспорта артефактов** (`POST /api/databases/restore/copy`, `GET /api/databases/restore/copy/status`, `POST /api/databases/export`):

| Поле | Точное правило валидации на клиенте |
| --- | --- |
| **`restore_node_agent_id`** | `required` (UUIDv7 целевого узла) |
| **`artifact_id`** | Регулярное выражение UUID `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}` |
| **`operation_id`** | Регулярное выражение UUID `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}` |
| **`target_name`** | **`[A-Za-z0-9_\-]{1,64}`** (целевая новая схема/БД) |
| **`totp`** *(экспорт и восстановление)* | **`[0-9]{6}`** (`inputmode="numeric"`, 6-значный код step-up MFA) |

> **Требования mTLS и таймаутов:** `database.artifact.read` и `database.artifact.restore_copy` требуют подтверждённого **mTLS** (`NOVUS_AGENT_GRPC_CLIENT_CA`). Конфигурация Nginx по умолчанию задаёт `proxy_read_timeout 620s` для `/api/databases/restore/copy`.

> **Напоминание о предзаполнении ролей:** роль `db_manager` наследует `viewer` и изначально не имеет **ни одной прямой выдачи `role_permissions`** в `0014`/`0042`. Администратор должен явно выдать `platform.database.manage`, `platform.database.backup.export` и/или `platform.database.backup.restore`, прежде чем делегировать обязанности DBA учётной записи `db_manager`.

---

## 2. Файлы, VFS и облачное хранилище (`/files`, `FileManagerFeatureModule.vue`)

### Изоляция и граница безопасности
- Режим `novus-agent` по умолчанию — **`scoped_runtime`**, ограничивающий все пути каталогом **`/var/lib/novus/volumes/{games,service,web}`** с защитой от побега через символические ссылки.
- Секреты Control-Plane (`/etc/novus/`, ключи TLS, `master.sealed`, `node.kek`, `active.pem`) никогда не доступны для просмотра.
- Расширение корневых каталогов до `/` требует явного `NOVUS_AGENT_VFS_POLICY_MODE=host_admin` (выводит предупреждение при запуске).
- Дополнительные ограничения путей (`ro`/`rw`) для пользователей и ролей могут задаваться через `vfs_access_rules` (`/api/iam/vfs-rules*`).

### Функции и компоненты рабочей области
- **Многооконный браузер** (`FileBrowserWindow.vue`, контекстное меню `FileContextMenu.vue`): открытие нескольких каталогов рядом, фильтрация через `searchQuery` и `treeFilter`, массовые действия с помощью флажков множественного выбора.
- **Редактор кода** (`CodeEditorModal.vue` / `MonacoEditor.vue`, `@guolao/vue-monaco-editor`): редактирование конфигураций и исходного кода с подсветкой синтаксиса и атомарным сохранением (`POST /api/vfs/write`).
- **Модальное окно просмотра изображений:** `vfs-image-preview`.
- **Операции:** `list`, `mkdir`, `move`, `copy`, `delete`, `chmod`, `compress`, `extract` (`/api/vfs/*`).
- **Облачный проводник VFS** (`CloudVfsExplorerSection.vue`): просмотр подключённых облачных хранилищ (`/api/vfs/cloud/{storages,list,stream,sha256,mkdir,delete}`).

### Режимы загрузки и жёсткие ограничения безопасности

| Режим / Действие | Ограничение / Поведение по умолчанию |
| --- | --- |
| **Стандартная проксируемая загрузка** | Максимум **`64 MiB`** на запрос в конфигурации Nginx по умолчанию (`/api/vfs/upload/`) |
| **Возобновляемая чанковая загрузка** (`upload/init`, `upload/chunk`, `upload/finalize`) | Чанки по **`4 MiB`**, всего до **`10 GiB`**, TTL сессии **`2 часа`** |
| **Прямая потоковая HTTPS-загрузка в VFS** (`upload-ticket`) | Обходит Nginx через выделенный HTTP/2-слушатель `novus-agent` (требуются все 4 переменные `NOVUS_AGENT_UPLOAD_*` на агенте; права ключа `0600`) |
| **Сжатие / распаковка архивов** | Макс. размер архива **`512 MiB`** · макс. **`10,000`** элементов · макс. **`1 GiB`** на один извлечённый файл · макс. **`4 GiB`** суммарно после распаковки |
| **Слушатель SFTP (`:2022`)** | **Только SFTP** — обработчики SSH shell и `exec` намеренно отключены |

---

## 3. Резервные копии и Restore Drill (`/backups`, `BackupsIndex.vue` + `GoRestoreDrill.vue`)

Выполняются асинхронно процессами `backup_tick`, `retention_purge` и `restore_drill_worker` в `novus-panel` в паре с исходящим воркером `panel_command_worker` в `novus-agent` (`backup.dispatch.durable.v1`).

### 4 основные вкладки
`sites` · `dbs` · `plans` · `storages`.

### Все 10 модальных окон резервного копирования и точные границы валидации

| ID модального окна | Назначение | Ключевые поля и валидация |
| --- | --- | --- |
| **`backups-storage-wizard`** | Мастер Smart Connect / **Rclone Crypt Zero-Knowledge AES-256-GCM** | `name`, `title`, `storage_class`, `chunk_size`, `path_layout.{base_folder,template}`, `rclone_params.{access_key_id,secret_access_key,bucket,endpoint,client_id,client_secret,host,port,user,pass,url}`, `encryption.{enabled,filename_encryption,password,salt}`, **`retention.max_days`** (`1..3650`), **`retention.max_copies`** (`1..500`) |
| **`backups-retention-modal`** | Политика хранения и автоочистка по квоте | **`max_days`** (`1..3650`), **`max_copies`** (`1..500`), **`quota_high_threshold`** (`50..99` %), **`quota_free_target`** (`5..50` %) |
| **`backups-plan-modal`** | CRUD-управление планами автоматического резервного копирования | `name`, `source_type`, `source_target`, `cloud_target`, `schedule_cron`, **`retention_days`** (`1..3650`), `active` |
| **`backups-dispatch-modal`** | Запуск резервного копирования по запросу в несколько хранилищ | `domain`, `db_name`, `selectedStorages`, `components.{database,nginx_vhost,ssl_certs,webroot}` |
| **`backups-recovery-key-modal`** | Экспорт/показ материалов восстановления Zero-Knowledge хранилища | Немедленно сохраните офлайн — при утере ключей шифрования облачные архивы невозможно восстановить |
| **`backups-create-site`** / **`backups-create-db`** | Ручное немедленное резервное копирование сайта или БД | `/api/backups/site`, `/api/backups/db` |
| **`backups-restore-site`** / **`backups-restore-db`** | Восстановление выбранного архива в цель | `/api/backups/restore/site`, `/api/backups/restore/db` |
| **`backups-confirm-modal`** | Подтверждение разрушающего действия | Удаляет выбранный артефакт/хранилище/план |

### Панель автоматических Restore Drill (`GoRestoreDrill.vue`, `<details data-panel-operations>`)
Проверяет возможность восстановления, разворачивая артефакт в изолированную временную цель, проверяя целостность и очищая её:
- **`artifact_id`** — `required`, регулярное выражение UUID (`maxlength=36`)
- **`operation_id`** — `required`, регулярное выражение UUID (`maxlength=36`)
- **`delivery_run_id`** — необязательный UUID (`GET /api/backups/delivery-runs`)
- **`backup_copy_totp`** — `^\d{6}$` (6-значная проверка step-up TOTP)

### Блокировка снимков и подписанные загрузки
- **Блокировка / разблокировка:** критически важные базовые копии можно заблокировать, чтобы `retention_purge` пропускал их.
- **Глобальный лимит хранения:** регулируется параметром `BACKUPS_GLOBAL_RETENTION_DAYS`.
- **Ссылки на скачивание:** подписываются ключом `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` и автоматически истекают.
- **Путь локального хранилища:** `/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS`.
