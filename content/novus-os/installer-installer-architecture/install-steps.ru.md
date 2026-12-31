---
id: installer-steps
cluster: novus-os
category: installer-installer-architecture
order: 40
status: active
version: 0.2.4-dev
title: "Справочник шагов установки"
description: "Подробный разбор всех 17 обязательных и 3 условных шагов, выполняемых novus-installer, с привязкой к командам, путям файловой системы, пользователям и обработчикам отката."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/INSTALL_STEPS.md
managed_by: sync_private_docs
---
# Справочник шагов установки

Каждый шаг в `internal/orchestrator/runner.go` выполняется внутри PTY через `bash -lc` с **таймаутом 15 минут** на шаг (либо как локальное действие Go). Все обязательные шаги выполняются последовательно; шаги 16a–16c являются условными.

## Полная таблица конвейера

| # | Шаг | Обработчик отката | Основные побочные эффекты |
| ---: | --- | --- | --- |
| 1 | Очистка кэша APT и несовместимых репозиториев | Нет | Удаляет `ondrej*.list`, `sury-php.list`, `mariadb*.list`; выполняет `apt-get update` |
| 2 | Системные зависимости | Нет | Выполняет `dpkg --configure -a`, снимает блокировки, устанавливает `curl wget git tar gzip unzip rsync jq openssl ca-certificates gnupg ufw` |
| 3 | Репозиторий PostgreSQL PGDG | Нет | Загружает `ACCC4CF8.asc`, записывает `/etc/apt/sources.list.d/pgdg.list`, выполняет `apt-get update -qq` |
| 4 | Пакеты стека и системные пользователи | Нет | Устанавливает `nginx fail2ban ufw certbot python3-certbot-nginx python3-certbot-dns-cloudflare openssh-server` + `postgresql` (локально, если `pg_lsclusters` еще не отображает кластер) / `postgresql-client` (внешне); создает системных пользователей `novus` и `novus_id` (`--no-create-home --shell /usr/sbin/nologin`); создает рабочие каталоги; включает `postgresql` (локально) и `nginx` |
| 5 | Настройка PostgreSQL | Нет | Локально: выполняет `/tmp/novus_pg_setup.sql` через `sudo -u postgres psql -v ON_ERROR_STOP=1`, создает роли `NOSUPERUSER NOCREATEDB NOCREATEROLE` (`novus_panel`, `novus_id`, `novus` с peer-аутентификацией) и БД `novus_os`, `novus_id`, `novus_sd` (или пользовательские имена), выдает право `CONNECT`. Внешне: выполняет `CREATE DATABASE ... \gexec` с `\|\| true` |
| 6 | Службы и межсетевой экран UFW | Нет | Включает `postgresql`, `nginx`, `fail2ban` (`\|\| true`); настраивает политику UFW по умолчанию (запрет входящих, разрешение исходящих); открывает `22/tcp`, `80/tcp`, `443/tcp`, `9443/tcp` (**не** открывает `8080/tcp`); выполняет `ufw --force enable` (`\|\| true`) |
| 7 | Установка бинарного файла `novus-agent` | Нет | Загружает бинарный файл из `NOVUS_INSTALLER_AGENT_BINARY_URL` (по умолчанию последний релиз `SGC-NOVUS/agent`) в `/tmp/novus-agent`, проверяет размер `>= 1024` байт (проверка контрольной суммы и подписи пока отсутствует), устанавливает с правами `0755` в `/usr/local/bin/novus-agent` |
| 8 | Обратный прокси Nginx и SSL | **Да** | Записывает `/etc/nginx/sites-available/novus-installer.conf`, создает символическую ссылку в `sites-enabled/`, удаляет `sites-enabled/default`. Настраивает `<domain>` → `127.0.0.1:18087` и (для не-IP хостов) `id.<domain>` → `127.0.0.1:18086` (`location = /health { return 404; }`). Запускает Certbot с **`-d <domain> -d id.<domain>`** (`letsencrypt` или `cloudflare`), записывает пользовательский сертификат (`custom`) или оставляет HTTP (`none` / IP-хост). |
| 9 | Развертывание Go-бинарников Panel | Нет | Загружает `novus-panel-go-linux-{amd64,arm64}.tar.gz` (с необязательным `NOVUS_INSTALLER_GITHUB_PAT` только для URL на `api.github.com`), проверяет размер `>= 10 KiB` и `tar -tzf` (контрольная сумма и подпись пока не проверяются), устанавливает `/usr/local/bin/{novus-panel,novus-id}` (`0755`), копирует `deploy/` и `database/` в `/opt/novus-deploy/` |
| 10 | Миграции PostgreSQL | Нет | Запускает `/opt/novus-deploy/deploy/migrate-postgres.sh` с `NOVUS_PG_MIGRATIONS_DIR=/opt/novus-deploy/database/migrations_pg` (локально: `sudo -u postgres`, `MIGRATE_AS_DATABASE_OWNER=1 GRANT_PANEL_RUNTIME=1`, плюс `novus-id-postgres-grants.sql`; внешне: `0`/`0` через DSN) |
| 11 | Секреты, `master.sealed`, mTLS CA и env | Нет | Запечатывает 32-байтный мастер-ключ в `/etc/novus/secrets/master.sealed` (`0640 root:novus`), создает пустой `master.sealed.next` (`0600`), записывает встроенный ключ реестра `module_registry_public_keys.json` (`0640 root:novus`), записывает `novus-panel.env` (`0640 root:novus`) и `novus-id.env` (`0640 root:novus_id`), генерирует CA/сертификаты ECDSA P-256 в `/etc/novus/tls/`, создает `/etc/novus/panel-go/node.kek` и `/etc/novus/id-go/active.pem` при отсутствии |
| 12 | Настройка systemd (`novus-id`, `novus-panel`) | Нет | Записывает защищенные unit-файлы (`/etc/systemd/system/novus-id.service` с `ExecStartPre=/usr/local/bin/novus-id --check`, `/etc/systemd/system/novus-panel.service` с `LoadCredential=master.sealed:...` и `--production`), выполняет `daemon-reload`, `enable`, `restart` |
| 13 | Проверка работоспособности | Нет | Опрашивает `GET http://127.0.0.1:18087/api/health` с заголовком `Host: <domain>`, до **20 попыток** (таймаут запроса 5 с, пауза 1 с). Завершается с ошибкой только при `502`/`503`/`504`, таймауте или ошибке соединения; прочие HTTP-статусы (включая `404`/`500`) считает признаком доступности |
| 14 | Инициализация локального агента и запечатывание `panel_nodes` | Нет | Генерирует UUIDv7 `agentUUID` + 32-байтный `stateKey`, записывает зашифрованные `/etc/novus/agent.yaml` (`0600`) и `/etc/novus/novus-agent.env` (`0600`), добавляет/обновляет `NOVUS_LOCAL_AGENT_ID` в `novus-panel.env`, устанавливает `novus-agent.service` + `20-resource-profile.conf`, включает/запускает `novus-agent`, добавляет локальный узел в `panel_nodes`, выполняет `novus-panel seal-node-grpc-secrets --apply && novus-panel seed-ref-options \|\| true` |
| 15 | Создание первого администратора NOVUS-ID | Нет | Хеширует пароль с помощью bcrypt (`DefaultCost`, максимум 72 байта), вставляет `NID-0000000` с ролью `global_admin` в `novus_id`, обновляет `nomenclature_counters`, выполняет `systemctl restart novus-panel` |
| 16a | *(Условный: `install_mode=restore`)* Восстановление из архива | Нет | **Недоступно в режиме Go:** завершается с ошибкой `legacy_php_bootstrap_removed` |
| 16b | *(Условный: заданы интеграции или защита входа)* Настройка среды выполнения | Нет | **Недоступно в режиме Go:** завершается с ошибкой `legacy_php_bootstrap_removed` |
| 16c | *(Условный: `tier2_cloudflare_zero_disk_kms`)* Развертывание Cloudflare KMS | Нет | **Недоступно в режиме Go:** завершается с ошибкой `legacy_php_bootstrap_removed` |
| 17 | Очистка временных артефактов установки | Нет | Удаляет `/tmp/novus-panel-go.tar.gz`, `/tmp/novus_panel_extract`, `/tmp/novus_pg_setup.sql`, выставляет права `0755` на `/usr/local/bin/{novus-panel,novus-id}` |
| 18 | Канонический манифест первичной загрузки | **Да** | Записывает `/etc/novus/manifest.json` (`0600`, `schema_version: "1.1"`, `db_target`: `"localhost"` для локальной БД или `host:port` для внешней, `panel_version: "latest"`) |

## Подробности сгенерированного Nginx (шаг 8)

- **Виртуальный хост панели (`<domain>`):** проксирует на `http://127.0.0.1:18087` с заголовками обновления WebSocket и таймаутом чтения `600s` на конечных точках `os-lifecycle/(apply|major-upgrade|snapshots)`.
- **Виртуальный хост идентификации (`id.<domain>`):** создается только для доменных имен (не IP); проксирует на `http://127.0.0.1:18086` и закрывает внешний `GET /health` кодом `404`.
- **Примечание о страницах ошибок:** сгенерированный шаблон ссылается на `/404.html`, `/502.html`, `/50x.html` и `/error.html` без указания `root` и без создания этих файлов. При необходимости добавьте собственные статические файлы.
- **Поведение TLS SAN (`v0.2.4-dev+`):** оба вызова Certbot (`letsencrypt` и `cloudflare`) передают `-d <domain> -d id.<domain>`, поэтому сертификат в `/etc/letsencrypt/live/<domain>/fullchain.pem` покрывает оба виртуальных хоста.

## Сгенерированные файлы окружения (шаги 11 и 14)

### `/etc/novus/secrets/novus-panel.env` (`0640 root:novus`)

Основные записываемые переменные: `NOVUS_PANEL_HTTP_ADDR=127.0.0.1:18087`, `NOVUS_PANEL_TRUSTED_PROXY_IP=127.0.0.1`, `NOVUS_PANEL_ENV_FILE=/dev/null`, `NOVUS_POSTGRES_DSN`, `NOVUS_ID_POSTGRES_DSN`, `NOVUS_PTY_ALLOWED_ORIGINS`, `NOVUS_NODE_SECRET_KEK_FILE`, `NOVUS_PANEL_UUID` (UUIDv7), `NOVUS_LOCAL_AGENT_ID` (добавляется на шаге 14), `NOVUS_AGENT_SHARED_SECRET`, `NOVUS_AGENT_GRPC_ENDPOINT=127.0.0.1:9443`, `NOVUS_AGENT_TLS_SERVER_NAME=localhost`, пути к сертификатам и CA mTLS, `NOVUS_PANEL_JWT_SECRET`, `NOVUS_PTY_TICKET_SECRET`, `NOVUS_LICENSE_ENFORCEMENT=off`, `NOVUS_SSL_MODE`, `NOVUS_MASTER_KEY_BACKEND`, `MODULE_REGISTRY_URL`, `MODULE_REGISTRY_SIGNATURE_KEYS_FILE` и необязательная `NOVUS_CLOUDFLARE_KMS_SHARED_SECRET_FILE`.

### `/etc/novus/secrets/novus-id.env` (`0640 root:novus_id`)

Основные записываемые переменные: `NOVUS_ID_HTTP_ADDR=127.0.0.1:18086`, `NOVUS_ID_ISSUER=https://id.<domain>`, `NOVUS_ID_POSTGRES_DSN`, `NOVUS_ID_SIGNER_FILE=/etc/novus/id-go/active.pem`, `NOVUS_ID_PORTAL_URL=https://<domain>/ru/account`, `NOVUS_ID_PUBLIC_SITE_URL=https://<domain>`.

### `/etc/novus/novus-agent.env` (`0600`)

Основные записываемые переменные: `NOVUS_AGENT_GRPC_LISTEN=127.0.0.1:9443`, пути mTLS, `DOCKER_SOCKET`, `STATE_FILE=/etc/novus/agent.yaml`, `STATE_ENCRYPTION_KEY`, `PANEL_URL`, `SHARED_SECRET`, `NOVUS_AGENT_RESOURCE_PROFILE="standard"`, `NOVUS_AGENT_VFS_POLICY_MODE="scoped_runtime"`.
