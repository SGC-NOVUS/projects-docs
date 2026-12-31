---
id: panel-core-env-vars
cluster: novus-os
category: panel-core-panel-core-reference
order: 20
status: active
version: 0.12.1-dev
title: "Справочник переменных окружения"
description: "Полный каталог переменных окружения, считываемых Go-бинарниками novus-panel и novus-id, сгруппированный по подсистемам."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/environment-variables.md
managed_by: sync_private_docs
---
# Справочник переменных окружения

Проверено непосредственно по исходному коду `core-go/` (тестовые переменные `*_TEST_*` опущены). Рабочие значения хранятся в `/etc/novus/secrets/novus-panel.env` (`0640 root:novus`) и `/etc/novus/secrets/novus-id.env` (`0640 root:novus_id`).

> **Примечание:** Устанавливайте `NOVUS_PANEL_ENV_FILE=/dev/null` в юнитах systemd, чтобы `novus-panel` полагался исключительно на директиву systemd `EnvironmentFile=`, а не читал файл `.env` с диска.

## 1. Ядро HTTP, TLS и мастер-ключ (`novus-panel`)

| Переменная | Примечания / Типичное значение |
| --- | --- |
| `NOVUS_PANEL_HTTP_ADDR` | `:8081` (значение по умолчанию для разработки), `127.0.0.1:18080` (шаблон env), `127.0.0.1:18087` (`novus-installer`) |
| `NOVUS_PANEL_TRUSTED_PROXY_IP` | IP обратного прокси, которому разрешено передавать заголовки с IP клиента (`127.0.0.1`) |
| `NOVUS_PANEL_ENV_FILE` | Необязательное переопределение файла env (`/dev/null` в systemd) |
| `NOVUS_PANEL_TLS_CERT` / `NOVUS_PANEL_TLS_KEY` | Необязательная прямая терминация TLS |
| `NOVUS_PANEL_UUID` | Идентификатор UUIDv7 панели, привязанный к сопряжённым агентам |
| `NOVUS_PANEL_GO_RELEASE_REPOSITORY` | Репозиторий GitHub, проверяемый на наличие обновлений (по умолчанию `SGC-NOVUS/panel` / `agent`) |
| `NOVUS_MASTER_KEY_HYBRID_SEALED_PATH` | Путь к `master.sealed` (передаётся через `LoadCredential=` в systemd) |
| `NOVUS_MASTER_KEK_B64` / `NOVUS_MASTER_KEY_KEK_B64` | Переопределение KEK в формате Base64 для операций с мастер-ключом |
| `NOVUS_NODE_SECRET_KEK_FILE` | Путь к `node.kek` (`/etc/novus/panel-go/node.kek`, `0600 novus:novus`) |
| `NOVUS_PANEL_ADMIN_USER` / `NOVUS_PANEL_ADMIN_PASS` | Необязательные переопределения для первичной инициализации или тестирования |

## 2. Базы данных (PostgreSQL 18 + необязательный Data-Plane)

| Переменная | Примечания |
| --- | --- |
| `NOVUS_POSTGRES_DSN` | Основной DSN PostgreSQL 18 для `novus_os` |
| `NOVUS_ID_POSTGRES_DSN` | DSN PostgreSQL 18 для базы идентификации `novus_id` |
| `NOVUS_MOUNT_IMPORT_POSTGRES_DSN` | Используется утилитой `cmd/novus-import-mounts` |
| `OS_DB_HOST`, `OS_DB_PORT`, `OS_DB_DATABASE`, `OS_DB_USERNAME`, `OS_DB_PASS_FILE` | Отдельные компоненты подключения к `novus_os` |
| `ID_DB_HOST`, `ID_DB_PORT`, `ID_DB_DATABASE`, `ID_DB_USERNAME`, `ID_DB_PASS_FILE` | Отдельные компоненты подключения к `novus_id` |
| `PAYLOAD_DB_HOST`, `PAYLOAD_DB_PORT`, `PAYLOAD_DB_DATABASE`, `PAYLOAD_DB_USERNAME`, `PAYLOAD_DB_PASS_FILE` | **Необязательная** клиентская база данных Data-Plane (например, MariaDB) для установок только на PG |

## 3. Аутентификация, JWT, PTY и внешний SSO (`novus-panel`)

| Переменная | Примечания |
| --- | --- |
| `NOVUS_PANEL_JWT_SECRET` | Секрет подписи для JWT панели |
| `NOVUS_PANEL_JWT_ISSUER` / `NOVUS_PANEL_JWT_AUDIENCE` | Клеймы издателя (issuer) и аудитории (audience) JWT |
| `NOVUS_PTY_TICKET_SECRET` | Секрет подписи одноразовых тикетов `/ws/instances/{nid}/pty` |
| `NOVUS_PTY_ALLOWED_ORIGINS` | Разделённый запятыми список разрешённых WebSocket-источников (Origin) браузера |
| `NOVUS_SSO_ISSUER` | URL внешнего издателя OIDC (например, `https://id.domain.com`) — также настраивается динамически в `panel_settings` (`sso_external`, с горячей перезагрузкой) |
| `NOVUS_SSO_ISSUER_LOOPBACK` | Необязательный локальный loopback-URL для серверного обнаружения и обмена токенов |
| `NOVUS_SSO_CLIENT_ID` | Идентификатор клиента OIDC |
| `NOVUS_SSO_CLIENT_SECRET_FILE` | Файл, содержащий секрет клиента OIDC |
| `NOVUS_SSO_ORIGIN` | Публичный Origin для формирования URI перенаправления (`https://panel.domain.com`) |
| `NOVUS_SSO_ONLY` | При включении принудительно требует вход через SSO (также управляется параметром в БД `enforce_panel_login`; `?local=1` открывает локальный аварийный вход) |
| `NOVUS_LICENSE_ENFORCEMENT` | `off` (по умолчанию) или `on` |
| `NOVUS_LICENSE_PUBLIC_KEY_B64` | Публичный ключ Ed25519 для проверки лицензии |
| `NOVUS_PANEL_LICENSE_TOKEN_FILE` | Путь к файлу токена лицензии |

## 4. Транспорт агента, загрузка и воркеры

| Переменная | Примечания |
| --- | --- |
| `NOVUS_LOCAL_AGENT_ID` | UUIDv7 локально размещённого `novus-agent` |
| `NOVUS_AGENT_GRPC_ENDPOINT` | Локальный эндпоинт по умолчанию (`127.0.0.1:9443`) |
| `NOVUS_AGENT_TLS_CA` / `NOVUS_AGENT_TLS_SERVER_NAME` | Доверенный CA и TLS SNI (`localhost`) для gRPC агента |
| `NOVUS_AGENT_SHARED_SECRET` *(резервный `AGENT_SHARED_SECRET`)* | Общий секрет HMAC |
| `NOVUS_AGENT_INGRESS_SIGNING_SECRET` | Необязательный выделенный секрет для аутентификации SFTP-доступа |
| `NOVUS_AGENT_TOKEN_ISSUER` / `NOVUS_AGENT_TOKEN_AUDIENCE` | Издатель и аудитория токенов агента |
| `NOVUS_AGENT_UPLOAD_HTTPS_URL` | Доступный браузеру выделенный эндпоинт загрузки на агенте |
| `NOVUS_PANEL_UPLOAD_AGENT_ID` | Точный зарегистрированный идентификатор агента, обрабатывающего прямые загрузки из браузера |
| `NOVUS_INSTANCE_TRANSFER_PREPARATION_ENABLED` | Запускает `transfer_preparation_worker`, если задано `true` |
| `NOVUS_INSTANCE_TRANSFER_ACTIVATION_ENABLED` | Включает этап активации переноса |
| `NOVUS_INSTANCE_TRANSFER_BRIDGE_ENABLED` | Включает транспорт моста переноса |
| `NOVUS_INSTANCE_TRANSFER_RETURN_ENABLED` | Включает оркестрацию обратного переноса |
| `NOVUS_NETWORK_CYCLE_AGENT_IDS` | Разделённый запятыми список ID агентов, включающих периодический воркер `runNetworkCycles` |
| `NOVUS_TRANSPORT_SEED_AGENT_ID`, `NOVUS_TRANSPORT_SEED_COMMAND_ID`, `NOVUS_TRANSPORT_SEED_COMMAND_TYPE`, `NOVUS_TRANSPORT_SEED_SCHEDULER_CONTRACT_VERSION`, `NOVUS_TRANSPORT_SEED_SUPPORTED_COMMANDS` | Необязательные параметры инициализации транспорта |

## 5. Резервные копии, IMS, интеграции и веб-сайты

| Переменная | Примечания |
| --- | --- |
| `BACKUPS_GLOBAL_RETENTION_DAYS` | Срок хранения по умолчанию для воркера очистки резервных копий |
| `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` | Ключ подписи для временных URL скачивания резервных копий |
| `NOVUS_BACKUP_STORAGE_PROVIDER` / `NOVUS_BACKUP_STORAGE_BUCKET` | Конфигурация удалённого хранилища резервных копий |
| `NOVUS_SD_ARCHIVE_MONTHS` | Срок хранения до архивации записей IMS воркером `sd_archiver` |
| `CLOUDFLARE_API_TOKEN` | Интеграция с Cloudflare DNS |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NOVUS_TELEGRAM_CALLBACK_TOKEN` | Интеграция уведомлений и обратных вызовов |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Необязательная конфигурация ИИ-провайдера |
| `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL` | Необязательная конфигурация OpenAI-совместимого провайдера |
| `NOVUS_WEBSITE_PHP_VERSION`, `NOVUS_WEBSITE_PHP_EXTENSIONS` | Значения по умолчанию для размещённых классических сайтов PHP |
| `NOVUS_PHP_INI_MEMORY_LIMIT`, `NOVUS_PHP_INI_UPLOAD_MAX_FILESIZE`, `NOVUS_PHP_INI_MAX_EXECUTION_TIME` | Значения PHP INI по умолчанию, передаваемые через интенты агента |

## 6. Автономный провайдер удостоверений (`novus-id`)

| Переменная | Примечания |
| --- | --- |
| `NOVUS_ID_HTTP_ADDR` | Обязательно должен быть loopback `ip:port` (по умолчанию `127.0.0.1:18086`) |
| `NOVUS_ID_POSTGRES_DSN` | Обязательна; должна указывать на базу данных `novus_id` |
| `NOVUS_ID_ISSUER` | Публичный URL издателя OIDC (например, `https://id.domain.com`) |
| `NOVUS_ID_SIGNER_FILE` | Приватный ключ RSA-2048 PKCS#8 (`/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) |
| `NOVUS_ID_PORTAL_URL` | URL перенаправления на портал учётной записи (например, `https://id.domain.com/account`) |
| `NOVUS_ID_PUBLIC_SITE` | Целевой адрес перенаправления для `GET /` на `novus-id` (переопределите, чтобы избежать жёстко заданного значения проекта по умолчанию) |
| `NOVUS_ID_PUBLIC_SITE_URL` | Базовый URL (Origin) публичного сайта |
| `NOVUS_ID_PASSKEY_ORIGIN` | Разрешённый Origin RP для WebAuthn |
| `NOVUS_ID_REGISTRATION_ENABLED` | Включает/отключает самостоятельную регистрацию `/register` |
| `NOVUS_ID_LEGACY_TOTP_SECRET_FILE` | Используется командой `import-panel-totp` |
| `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS` | Предыдущие публичные ключи RSA, сохраняемые в `jwks.json` на время ротации ключей подписи |
