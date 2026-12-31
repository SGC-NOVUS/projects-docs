---
id: panel-core-env-vars
cluster: novus-os
category: panel-core-panel-core-reference
order: 20
status: active
version: 0.12.1-dev
title: "Довідник змінних середовища"
description: "Повний каталог змінних середовища, що зчитуються Go-бінарниками novus-panel та novus-id, згрупований за підсистемами."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/environment-variables.md
managed_by: sync_private_docs
---
# Довідник змінних середовища

Перевірено безпосередньо за вихідним кодом `core-go/` (тестові змінні `*_TEST_*` опущено). Робочі значення зберігаються в `/etc/novus/secrets/novus-panel.env` (`0640 root:novus`) та `/etc/novus/secrets/novus-id.env` (`0640 root:novus_id`).

> **Примітка:** Встановлюйте `NOVUS_PANEL_ENV_FILE=/dev/null` у юнітах systemd, щоб `novus-panel` покладався виключно на директиву systemd `EnvironmentFile=`, а не читав файл `.env` із диска.

## 1. Ядро HTTP, TLS і майстер-ключ (`novus-panel`)

| Змінна | Примітки / Типове значення |
| --- | --- |
| `NOVUS_PANEL_HTTP_ADDR` | `:8081` (типово для розробки), `127.0.0.1:18080` (шаблон env), `127.0.0.1:18087` (`novus-installer`) |
| `NOVUS_PANEL_TRUSTED_PROXY_IP` | IP зворотного проксі, якому дозволено передавати заголовки з IP клієнта (`127.0.0.1`) |
| `NOVUS_PANEL_ENV_FILE` | Необов'язкове перевизначення файлу env (`/dev/null` у systemd) |
| `NOVUS_PANEL_TLS_CERT` / `NOVUS_PANEL_TLS_KEY` | Необов'язкова пряма термінація TLS |
| `NOVUS_PANEL_UUID` | Ідентифікатор UUIDv7 панелі, прив'язаний до сполучених агентів |
| `NOVUS_PANEL_GO_RELEASE_REPOSITORY` | Репозиторій GitHub, що перевіряється на наявність оновлень (типово `SGC-NOVUS/panel` / `agent`) |
| `NOVUS_MASTER_KEY_HYBRID_SEALED_PATH` | Шлях до `master.sealed` (передається через `LoadCredential=` у systemd) |
| `NOVUS_MASTER_KEK_B64` / `NOVUS_MASTER_KEY_KEK_B64` | Перевизначення KEK у форматі Base64 для операцій із майстер-ключем |
| `NOVUS_NODE_SECRET_KEK_FILE` | Шлях до `node.kek` (`/etc/novus/panel-go/node.kek`, `0600 novus:novus`) |
| `NOVUS_PANEL_ADMIN_USER` / `NOVUS_PANEL_ADMIN_PASS` | Необов'язкові перевизначення для первинної ініціалізації або тестування |

## 2. Бази даних (PostgreSQL 18 + необов'язковий Data-Plane)

| Змінна | Примітки |
| --- | --- |
| `NOVUS_POSTGRES_DSN` | Основний DSN PostgreSQL 18 для `novus_os` |
| `NOVUS_ID_POSTGRES_DSN` | DSN PostgreSQL 18 для бази ідентифікації `novus_id` |
| `NOVUS_MOUNT_IMPORT_POSTGRES_DSN` | Використовується утилітою `cmd/novus-import-mounts` |
| `OS_DB_HOST`, `OS_DB_PORT`, `OS_DB_DATABASE`, `OS_DB_USERNAME`, `OS_DB_PASS_FILE` | Окремі компоненти підключення до `novus_os` |
| `ID_DB_HOST`, `ID_DB_PORT`, `ID_DB_DATABASE`, `ID_DB_USERNAME`, `ID_DB_PASS_FILE` | Окремі компоненти підключення до `novus_id` |
| `PAYLOAD_DB_HOST`, `PAYLOAD_DB_PORT`, `PAYLOAD_DB_DATABASE`, `PAYLOAD_DB_USERNAME`, `PAYLOAD_DB_PASS_FILE` | **Необов'язкова** клієнтська база даних Data-Plane (наприклад, MariaDB) для інсталяцій лише на PG |

## 3. Автентифікація, JWT, PTY і зовнішній SSO (`novus-panel`)

| Змінна | Примітки |
| --- | --- |
| `NOVUS_PANEL_JWT_SECRET` | Секрет підпису для JWT панелі |
| `NOVUS_PANEL_JWT_ISSUER` / `NOVUS_PANEL_JWT_AUDIENCE` | Клейми видавця (issuer) та аудиторії (audience) JWT |
| `NOVUS_PTY_TICKET_SECRET` | Секрет підпису одноразових тикетів `/ws/instances/{nid}/pty` |
| `NOVUS_PTY_ALLOWED_ORIGINS` | Перелік дозволених WebSocket-джерел (Origin) браузера, розділених комами |
| `NOVUS_SSO_ISSUER` | URL зовнішнього видавця OIDC (наприклад, `https://id.domain.com`) — також налаштовується динамічно в `panel_settings` (`sso_external`, із гарячим перезавантаженням) |
| `NOVUS_SSO_ISSUER_LOOPBACK` | Необов'язковий локальний loopback-URL для серверного виявлення та обміну токенів |
| `NOVUS_SSO_CLIENT_ID` | Ідентифікатор клієнта OIDC |
| `NOVUS_SSO_CLIENT_SECRET_FILE` | Файл, що містить секрет клієнта OIDC |
| `NOVUS_SSO_ORIGIN` | Публічний Origin для формування URI перенаправлення (`https://panel.domain.com`) |
| `NOVUS_SSO_ONLY` | У разі ввімкнення примусово вимагає вхід через SSO (також керується параметром у БД `enforce_panel_login`; `?local=1` відкриває локальний аварійний вхід) |
| `NOVUS_LICENSE_ENFORCEMENT` | `off` (типово) або `on` |
| `NOVUS_LICENSE_PUBLIC_KEY_B64` | Публічний ключ Ed25519 для перевірки ліцензії |
| `NOVUS_PANEL_LICENSE_TOKEN_FILE` | Шлях до файлу токена ліцензії |

## 4. Транспорт агента, завантаження та воркери

| Змінна | Примітки |
| --- | --- |
| `NOVUS_LOCAL_AGENT_ID` | UUIDv7 локально розміщеного `novus-agent` |
| `NOVUS_AGENT_GRPC_ENDPOINT` | Локальний ендпоінт за замовчуванням (`127.0.0.1:9443`) |
| `NOVUS_AGENT_TLS_CA` / `NOVUS_AGENT_TLS_SERVER_NAME` | Довірений CA та TLS SNI (`localhost`) для gRPC агента |
| `NOVUS_AGENT_SHARED_SECRET` *(резервний `AGENT_SHARED_SECRET`)* | Спільний секрет HMAC |
| `NOVUS_AGENT_INGRESS_SIGNING_SECRET` | Необов'язковий виділений секрет для автентифікації SFTP-доступу |
| `NOVUS_AGENT_TOKEN_ISSUER` / `NOVUS_AGENT_TOKEN_AUDIENCE` | Видавець та аудиторія токенів агента |
| `NOVUS_AGENT_UPLOAD_HTTPS_URL` | Доступний браузеру виділений ендпоінт завантаження на агенті |
| `NOVUS_PANEL_UPLOAD_AGENT_ID` | Точний зареєстрований ідентифікатор агента, що обробляє прямі завантаження з браузера |
| `NOVUS_INSTANCE_TRANSFER_PREPARATION_ENABLED` | Запускає `transfer_preparation_worker`, якщо задано `true` |
| `NOVUS_INSTANCE_TRANSFER_ACTIVATION_ENABLED` | Вмикає етап активації перенесення |
| `NOVUS_INSTANCE_TRANSFER_BRIDGE_ENABLED` | Вмикає транспорт моста перенесення |
| `NOVUS_INSTANCE_TRANSFER_RETURN_ENABLED` | Вмикає оркестрацію зворотного перенесення |
| `NOVUS_NETWORK_CYCLE_AGENT_IDS` | Перелік ID агентів, розділених комами, що вмикає періодичний воркер `runNetworkCycles` |
| `NOVUS_TRANSPORT_SEED_AGENT_ID`, `NOVUS_TRANSPORT_SEED_COMMAND_ID`, `NOVUS_TRANSPORT_SEED_COMMAND_TYPE`, `NOVUS_TRANSPORT_SEED_SCHEDULER_CONTRACT_VERSION`, `NOVUS_TRANSPORT_SEED_SUPPORTED_COMMANDS` | Необов'язкові параметри ініціалізації транспорту |

## 5. Резервні копії, IMS, інтеграції та вебсайти

| Змінна | Примітки |
| --- | --- |
| `BACKUPS_GLOBAL_RETENTION_DAYS` | Строк зберігання за замовчуванням для воркера очищення резервних копій |
| `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` | Ключ підпису для тимчасових URL завантаження резервних копій |
| `NOVUS_BACKUP_STORAGE_PROVIDER` / `NOVUS_BACKUP_STORAGE_BUCKET` | Конфігурація віддаленого сховища резервних копій |
| `NOVUS_SD_ARCHIVE_MONTHS` | Строк зберігання до архівації записів IMS воркером `sd_archiver` |
| `CLOUDFLARE_API_TOKEN` | Інтеграція з Cloudflare DNS |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NOVUS_TELEGRAM_CALLBACK_TOKEN` | Інтеграція сповіщень і зворотних викликів |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Необов'язкова конфігурація ШІ-провайдера |
| `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL` | Необов'язкова конфігурація OpenAI-сумісного провайдера |
| `NOVUS_WEBSITE_PHP_VERSION`, `NOVUS_WEBSITE_PHP_EXTENSIONS` | Типові значення для розміщених класичних сайтів PHP |
| `NOVUS_PHP_INI_MEMORY_LIMIT`, `NOVUS_PHP_INI_UPLOAD_MAX_FILESIZE`, `NOVUS_PHP_INI_MAX_EXECUTION_TIME` | Типові значення PHP INI, що передаються через інтенти агента |

## 6. Автономний провайдер посвідчень (`novus-id`)

| Змінна | Примітки |
| --- | --- |
| `NOVUS_ID_HTTP_ADDR` | Обов'язково має бути loopback `ip:port` (типово `127.0.0.1:18086`) |
| `NOVUS_ID_POSTGRES_DSN` | Обов'язкова; має вказувати на базу даних `novus_id` |
| `NOVUS_ID_ISSUER` | Публічний URL видавця OIDC (наприклад, `https://id.domain.com`) |
| `NOVUS_ID_SIGNER_FILE` | Приватний ключ RSA-2048 PKCS#8 (`/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) |
| `NOVUS_ID_PORTAL_URL` | URL перенаправлення на портал облікового запису (наприклад, `https://id.domain.com/account`) |
| `NOVUS_ID_PUBLIC_SITE` | Цільова адреса перенаправлення для `GET /` на `novus-id` (перевизначте, щоб уникнути жорстко заданого типового значення проєкту) |
| `NOVUS_ID_PUBLIC_SITE_URL` | Базовий URL (Origin) публічного сайту |
| `NOVUS_ID_PASSKEY_ORIGIN` | Дозволений Origin RP для WebAuthn |
| `NOVUS_ID_REGISTRATION_ENABLED` | Вмикає/вимикає самостійну реєстрацію `/register` |
| `NOVUS_ID_LEGACY_TOTP_SECRET_FILE` | Використовується командою `import-panel-totp` |
| `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS` | Попередні публічні ключі RSA, які зберігаються в `jwks.json` на час ротації ключів підпису |
