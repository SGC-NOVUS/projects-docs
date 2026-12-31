---
id: user-resources-workflows
cluster: novus-os
category: panel-core-panel-core-manual
order: 60
status: active
version: 0.12.1-dev
title: "Ресурси: бази даних, файли та резервні копії"
description: "Детальний посібник із розділів «Бази даних» (/databases + GoDatabases.vue), «Файли» VFS і хмарного провідника (/files), SFTP (:2022) і «Резервні копії» (/backups + 10 модальних вікон + Rclone Crypt Zero-Knowledge + GoRestoreDrill.vue)."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/resources-workflows.md
managed_by: sync_private_docs
---
# Ресурси: бази даних, файли та резервні копії

Охоплює групу бічного меню **Resources**: **Databases (`/databases`)**, **Files (`/files`)** та **Backups (`/backups`)**.

---

## 1. Бази даних (`/databases`, `DatabasesIndex.vue` + `GoDatabases.vue`)

Сховища PostgreSQL 18 площини Control-Plane (`novus_os`, `novus_id`, `novus_sd`) **суворо ізольовані** та ніколи не відкриваються як цільові БД орендарів. Користувацькі бази даних працюють на опціональній MariaDB 11.4+ (`PAYLOAD_DB_*`) або локальних СКБД вузла, керованих через підписані інтенти `novus-agent` (`database.*`).

### Основні вкладки та модальні вікна (`DatabasesIndex.vue`)
- **Вкладки:** `databases` · `users`.
- **Модальні вікна:**
  - `databases-create-db` — **`name`** (обов'язково), `charset`, `collation` (`POST /api/databases/create`)
  - `databases-user-modal` — **`user`** (обов'язково), `host`, `password` (`/users/create`, `/users/password`, `/users/drop`)
  - `databases-grants-modal` — призначення/відкликання привілеїв на рівні БД і скидання привілеїв (`/flush-privileges`)
  - `databases-tables-drawer` — перегляд таблиць лише для читання
- **Передумова щодо вузла:** необхідно вибрати непорожній `nodeAgentId` (`GET /api/databases/nodes`).

### Панель операцій середовища виконання Go (`GoDatabases.vue`, `<details data-panel-operations>`)
Вбудована у Go-збірку для **перевіреного за mTLS відновлення/копіювання та експорту артефактів** (`POST /api/databases/restore/copy`, `GET /api/databases/restore/copy/status`, `POST /api/databases/export`):

| Поле | Точне правило валідації на клієнті |
| --- | --- |
| **`restore_node_agent_id`** | `required` (UUIDv7 цільового вузла) |
| **`artifact_id`** | Регулярний вираз UUID `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}` |
| **`operation_id`** | Регулярний вираз UUID `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}` |
| **`target_name`** | **`[A-Za-z0-9_\-]{1,64}`** (цільова нова схема/БД) |
| **`totp`** *(експорт і відновлення)* | **`[0-9]{6}`** (`inputmode="numeric"`, 6-значний код step-up MFA) |

> **Вимоги mTLS і таймаутів:** `database.artifact.read` і `database.artifact.restore_copy` вимагають підтвердженого **mTLS** (`NOVUS_AGENT_GRPC_CLIENT_CA`). Типова конфігурація Nginx задає `proxy_read_timeout 620s` для `/api/databases/restore/copy`.

> **Нагадування щодо попереднього заповнення ролей:** роль `db_manager` успадковує `viewer` і початково не має **жодного прямого призначення `role_permissions`** у `0014`/`0042`. Адміністратор має явно надати `platform.database.manage`, `platform.database.backup.export` та/або `platform.database.backup.restore`, перш ніж делегувати обов'язки DBA обліковому запису `db_manager`.

---

## 2. Файли, VFS і хмарне сховище (`/files`, `FileManagerFeatureModule.vue`)

### Ізоляція та межа безпеки
- Типовий режим `novus-agent` — **`scoped_runtime`**, що обмежує всі шляхи каталогом **`/var/lib/novus/volumes/{games,service,web}`** із захистом від виходу через символічні посилання.
- Секрети Control-Plane (`/etc/novus/`, ключі TLS, `master.sealed`, `node.kek`, `active.pem`) ніколи не доступні для перегляду.
- Розширення кореневих каталогів до `/` вимагає явного `NOVUS_AGENT_VFS_POLICY_MODE=host_admin` (виводить попередження під час запуску).
- Додаткові обмеження шляхів (`ro`/`rw`) для користувачів і ролей можуть задаватися через `vfs_access_rules` (`/api/iam/vfs-rules*`).

### Функції та компоненти робочої області
- **Багатовіконний браузер** (`FileBrowserWindow.vue`, контекстне меню `FileContextMenu.vue`): відкриття кількох каталогів поруч, фільтрація через `searchQuery` і `treeFilter`, масові дії за допомогою прапорців множинного вибору.
- **Редактор коду** (`CodeEditorModal.vue` / `MonacoEditor.vue`, `@guolao/vue-monaco-editor`): редагування конфігурацій і вихідного коду з підсвічуванням синтаксису та атомарним збереженням (`POST /api/vfs/write`).
- **Модальне вікно перегляду зображень:** `vfs-image-preview`.
- **Операції:** `list`, `mkdir`, `move`, `copy`, `delete`, `chmod`, `compress`, `extract` (`/api/vfs/*`).
- **Хмарний провідник VFS** (`CloudVfsExplorerSection.vue`): перегляд підключених хмарних сховищ (`/api/vfs/cloud/{storages,list,stream,sha256,mkdir,delete}`).

### Режими завантаження та жорсткі обмеження безпеки

| Режим / Дія | Типове обмеження / Поведінка |
| --- | --- |
| **Стандартне проксоване завантаження** | Максимум **`64 MiB`** на запит у типовій конфігурації Nginx (`/api/vfs/upload/`) |
| **Відновлюване завантаження фрагментами** (`upload/init`, `upload/chunk`, `upload/finalize`) | Фрагменти по **`4 MiB`**, усього до **`10 GiB`**, TTL сесії **`2 години`** |
| **Пряме потокове HTTPS-завантаження у VFS** (`upload-ticket`) | Обходить Nginx через виділений HTTP/2-слухач `novus-agent` (потрібні всі 4 змінні `NOVUS_AGENT_UPLOAD_*` на агенті; права ключа `0600`) |
| **Стиснення / розпакування архівів** | Макс. розмір архіву **`512 MiB`** · макс. **`10,000`** елементів · макс. **`1 GiB`** на один видобутий файл · макс. **`4 GiB`** сумарно після розпакування |
| **Слухач SFTP (`:2022`)** | **Лише SFTP** — обробники SSH shell та `exec` навмисно вимкнено |

---

## 3. Резервні копії та Restore Drill (`/backups`, `BackupsIndex.vue` + `GoRestoreDrill.vue`)

Виконуються асинхронно процесами `backup_tick`, `retention_purge` і `restore_drill_worker` у `novus-panel` у парі з вихідним воркером `panel_command_worker` у `novus-agent` (`backup.dispatch.durable.v1`).

### 4 основні вкладки
`sites` · `dbs` · `plans` · `storages`.

### Усі 10 модальних вікон резервного копіювання та точні межі валідації

| ID модального вікна | Призначення | Ключові поля та валідація |
| --- | --- | --- |
| **`backups-storage-wizard`** | Майстер Smart Connect / **Rclone Crypt Zero-Knowledge AES-256-GCM** | `name`, `title`, `storage_class`, `chunk_size`, `path_layout.{base_folder,template}`, `rclone_params.{access_key_id,secret_access_key,bucket,endpoint,client_id,client_secret,host,port,user,pass,url}`, `encryption.{enabled,filename_encryption,password,salt}`, **`retention.max_days`** (`1..3650`), **`retention.max_copies`** (`1..500`) |
| **`backups-retention-modal`** | Політика зберігання та автоочищення за квотою | **`max_days`** (`1..3650`), **`max_copies`** (`1..500`), **`quota_high_threshold`** (`50..99` %), **`quota_free_target`** (`5..50` %) |
| **`backups-plan-modal`** | CRUD-керування планами автоматичного резервного копіювання | `name`, `source_type`, `source_target`, `cloud_target`, `schedule_cron`, **`retention_days`** (`1..3650`), `active` |
| **`backups-dispatch-modal`** | Запуск резервного копіювання за запитом у кілька сховищ | `domain`, `db_name`, `selectedStorages`, `components.{database,nginx_vhost,ssl_certs,webroot}` |
| **`backups-recovery-key-modal`** | Експорт/показ матеріалів відновлення Zero-Knowledge сховища | Негайно збережіть офлайн — у разі втрати ключів шифрування хмарні архіви неможливо відновити |
| **`backups-create-site`** / **`backups-create-db`** | Ручне негайне резервне копіювання сайту або БД | `/api/backups/site`, `/api/backups/db` |
| **`backups-restore-site`** / **`backups-restore-db`** | Відновлення вибраного архіву в ціль | `/api/backups/restore/site`, `/api/backups/restore/db` |
| **`backups-confirm-modal`** | Підтвердження руйнівної дії | Видаляє вибраний артефакт/сховище/план |

### Панель автоматичних Restore Drill (`GoRestoreDrill.vue`, `<details data-panel-operations>`)
Перевіряє можливість відновлення, розгортаючи артефакт в ізольовану тимчасову ціль, перевіряючи цілісність та очищаючи її:
- **`artifact_id`** — `required`, регулярний вираз UUID (`maxlength=36`)
- **`operation_id`** — `required`, регулярний вираз UUID (`maxlength=36`)
- **`delivery_run_id`** — необов'язковий UUID (`GET /api/backups/delivery-runs`)
- **`backup_copy_totp`** — `^\d{6}$` (6-значна перевірка step-up TOTP)

### Блокування знімків і підписані завантаження
- **Блокування / розблокування:** критично важливі базові копії можна заблокувати, щоб `retention_purge` пропускав їх.
- **Глобальний ліміт зберігання:** регулюється параметром `BACKUPS_GLOBAL_RETENTION_DAYS`.
- **Посилання на завантаження:** підписуються ключем `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` і автоматично втрачають чинність.
- **Шлях локального сховища:** `/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS`.
