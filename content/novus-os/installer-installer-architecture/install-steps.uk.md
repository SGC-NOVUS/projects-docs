---
id: installer-steps
cluster: novus-os
category: installer-installer-architecture
order: 40
status: active
version: 0.2.4-dev
title: "Довідник кроків встановлення"
description: "Детальний розбір усіх 17 обов’язкових і 3 умовних кроків, що виконуються novus-installer, із прив’язкою до команд, шляхів файлової системи, користувачів і обробників відкату."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/INSTALL_STEPS.md
managed_by: sync_private_docs
---
# Довідник кроків встановлення

Кожен крок в `internal/orchestrator/runner.go` виконується всередині PTY через `bash -lc` із **таймаутом 15 хвилин** на крок (або як локальна дія Go). Усі обов’язкові кроки виконуються послідовно; кроки 16a–16c є умовними.

## Повна таблиця конвеєра

| # | Крок | Обробник відкату | Основні побічні ефекти |
| ---: | --- | --- | --- |
| 1 | Очищення кешу APT і несумісних репозиторіїв | Ні | Видаляє `ondrej*.list`, `sury-php.list`, `mariadb*.list`; виконує `apt-get update` |
| 2 | Системні залежності | Ні | Виконує `dpkg --configure -a`, знімає блокування, встановлює `curl wget git tar gzip unzip rsync jq openssl ca-certificates gnupg ufw` |
| 3 | Репозиторій PostgreSQL PGDG | Ні | Завантажує `ACCC4CF8.asc`, записує `/etc/apt/sources.list.d/pgdg.list`, виконує `apt-get update -qq` |
| 4 | Пакети стека та системні користувачі | Ні | Встановлює `nginx fail2ban ufw certbot python3-certbot-nginx python3-certbot-dns-cloudflare openssh-server` + `postgresql` (локально, якщо `pg_lsclusters` ще не показує кластер) / `postgresql-client` (зовнішньо); створює системних користувачів `novus` і `novus_id` (`--no-create-home --shell /usr/sbin/nologin`); створює робочі каталоги; вмикає `postgresql` (локально) і `nginx` |
| 5 | Налаштування PostgreSQL | Ні | Локально: виконує `/tmp/novus_pg_setup.sql` через `sudo -u postgres psql -v ON_ERROR_STOP=1`, створює ролі `NOSUPERUSER NOCREATEDB NOCREATEROLE` (`novus_panel`, `novus_id`, `novus` із peer-автентифікацією) і БД `novus_os`, `novus_id`, `novus_sd` (або власні назви), надає право `CONNECT`. Зовнішньо: виконує `CREATE DATABASE ... \gexec` із `\|\| true` |
| 6 | Служби та міжмережевий екран UFW | Ні | Вмикає `postgresql`, `nginx`, `fail2ban` (`\|\| true`); налаштовує політику UFW за замовчуванням (заборона вхідних, дозвіл вихідних); дозволяє `22/tcp`, `80/tcp`, `443/tcp`, `9443/tcp` (**не** відкриває `8080/tcp`); виконує `ufw --force enable` (`\|\| true`) |
| 7 | Встановлення бінарного файлу `novus-agent` | Ні | Завантажує бінарний файл із `NOVUS_INSTALLER_AGENT_BINARY_URL` (за замовчуванням останній реліз `SGC-NOVUS/agent`) до `/tmp/novus-agent`, перевіряє розмір `>= 1024` байти (перевірка контрольної суми та підпису наразі відсутня), встановлює з правами `0755` у `/usr/local/bin/novus-agent` |
| 8 | Зворотний проксі Nginx і SSL | **Так** | Записує `/etc/nginx/sites-available/novus-installer.conf`, створює символічне посилання в `sites-enabled/`, видаляє `sites-enabled/default`. Налаштовує `<domain>` → `127.0.0.1:18087` і (для не-IP хостів) `id.<domain>` → `127.0.0.1:18086` (`location = /health { return 404; }`). Запускає Certbot із **`-d <domain> -d id.<domain>`** (`letsencrypt` або `cloudflare`), записує власний сертифікат (`custom`) або залишає HTTP (`none` / IP-хост). |
| 9 | Розгортання Go-бінарників Panel | Ні | Завантажує `novus-panel-go-linux-{amd64,arm64}.tar.gz` (із необов’язковим `NOVUS_INSTALLER_GITHUB_PAT` лише для URL на `api.github.com`), перевіряє розмір `>= 10 KiB` та `tar -tzf` (контрольна сума та підпис наразі не перевіряються), встановлює `/usr/local/bin/{novus-panel,novus-id}` (`0755`), копіює `deploy/` і `database/` до `/opt/novus-deploy/` |
| 10 | Міграції PostgreSQL | Ні | Запускає `/opt/novus-deploy/deploy/migrate-postgres.sh` із `NOVUS_PG_MIGRATIONS_DIR=/opt/novus-deploy/database/migrations_pg` (локально: `sudo -u postgres`, `MIGRATE_AS_DATABASE_OWNER=1 GRANT_PANEL_RUNTIME=1`, плюс `novus-id-postgres-grants.sql`; зовнішньо: `0`/`0` через DSN) |
| 11 | Секрети, `master.sealed`, mTLS CA та env | Ні | Запечатує 32-байтний майстер-ключ у `/etc/novus/secrets/master.sealed` (`0640 root:novus`), створює порожній `master.sealed.next` (`0600`), записує вбудований ключ реєстру `module_registry_public_keys.json` (`0640 root:novus`), записує `novus-panel.env` (`0640 root:novus`) і `novus-id.env` (`0640 root:novus_id`), генерує CA/сертифікати ECDSA P-256 у `/etc/novus/tls/`, створює `/etc/novus/panel-go/node.kek` і `/etc/novus/id-go/active.pem` за їхньої відсутності |
| 12 | Налаштування systemd (`novus-id`, `novus-panel`) | Ні | Записує захищені unit-файли (`/etc/systemd/system/novus-id.service` із `ExecStartPre=/usr/local/bin/novus-id --check`, `/etc/systemd/system/novus-panel.service` із `LoadCredential=master.sealed:...` і `--production`), виконує `daemon-reload`, `enable`, `restart` |
| 13 | Перевірка працездатності | Ні | Опитує `GET http://127.0.0.1:18087/api/health` із заголовком `Host: <domain>`, до **20 спроб** (таймаут запиту 5 с, пауза 1 с). Завершується помилкою лише за `502`/`503`/`504`, таймауту або помилки з’єднання; інші HTTP-статуси (включно з `404`/`500`) вважає ознакою доступності |
| 14 | Ініціалізація локального агента та запечатування `panel_nodes` | Ні | Генерує UUIDv7 `agentUUID` + 32-байтний `stateKey`, записує зашифровані `/etc/novus/agent.yaml` (`0600`) і `/etc/novus/novus-agent.env` (`0600`), додає або оновлює `NOVUS_LOCAL_AGENT_ID` у `novus-panel.env`, встановлює `novus-agent.service` + `20-resource-profile.conf`, вмикає/запускає `novus-agent`, додає локальний вузол у `panel_nodes`, виконує `novus-panel seal-node-grpc-secrets --apply && novus-panel seed-ref-options \|\| true` |
| 15 | Створення першого адміністратора NOVUS-ID | Ні | Хешує пароль за допомогою bcrypt (`DefaultCost`, максимум 72 байти), вставляє `NID-0000000` із роллю `global_admin` у `novus_id`, оновлює `nomenclature_counters`, виконує `systemctl restart novus-panel` |
| 16a | *(Умовний: `install_mode=restore`)* Відновлення з архіву | Ні | **Недоступно в режимі Go:** завершується помилкою `legacy_php_bootstrap_removed` |
| 16b | *(Умовний: задано інтеграції або захист входу)* Налаштування середовища виконання | Ні | **Недоступно в режимі Go:** завершується помилкою `legacy_php_bootstrap_removed` |
| 16c | *(Умовний: `tier2_cloudflare_zero_disk_kms`)* Розгортання Cloudflare KMS | Ні | **Недоступно в режимі Go:** завершується помилкою `legacy_php_bootstrap_removed` |
| 17 | Очищення тимчасових артефактів встановлення | Ні | Видаляє `/tmp/novus-panel-go.tar.gz`, `/tmp/novus_panel_extract`, `/tmp/novus_pg_setup.sql`, встановлює права `0755` на `/usr/local/bin/{novus-panel,novus-id}` |
| 18 | Канонічний маніфест початкового завантаження | **Так** | Записує `/etc/novus/manifest.json` (`0600`, `schema_version: "1.1"`, `db_target`: `"localhost"` для локальної БД або `host:port` для зовнішньої, `panel_version: "latest"`) |

## Деталі згенерованого Nginx (крок 8)

- **Віртуальний хост панелі (`<domain>`):** проксіює на `http://127.0.0.1:18087` із заголовками оновлення WebSocket і таймаутом читання `600s` на кінцевих точках `os-lifecycle/(apply|major-upgrade|snapshots)`.
- **Віртуальний хост ідентифікації (`id.<domain>`):** створюється лише для доменних імен (не IP); проксіює на `http://127.0.0.1:18086` і закриває зовнішній `GET /health` кодом `404`.
- **Примітка про сторінки помилок:** згенерований шаблон посилається на `/404.html`, `/502.html`, `/50x.html` і `/error.html` без задання `root` і без створення цих файлів. За потреби додайте власні статичні файли.
- **Поведінка TLS SAN (`v0.2.4-dev+`):** обидва виклики Certbot (`letsencrypt` і `cloudflare`) передають `-d <domain> -d id.<domain>`, тож сертифікат у `/etc/letsencrypt/live/<domain>/fullchain.pem` покриває обидва віртуальні хости.

## Згенеровані файли середовища (кроки 11 і 14)

### `/etc/novus/secrets/novus-panel.env` (`0640 root:novus`)

Основні змінні, що записуються: `NOVUS_PANEL_HTTP_ADDR=127.0.0.1:18087`, `NOVUS_PANEL_TRUSTED_PROXY_IP=127.0.0.1`, `NOVUS_PANEL_ENV_FILE=/dev/null`, `NOVUS_POSTGRES_DSN`, `NOVUS_ID_POSTGRES_DSN`, `NOVUS_PTY_ALLOWED_ORIGINS`, `NOVUS_NODE_SECRET_KEK_FILE`, `NOVUS_PANEL_UUID` (UUIDv7), `NOVUS_LOCAL_AGENT_ID` (додається на кроці 14), `NOVUS_AGENT_SHARED_SECRET`, `NOVUS_AGENT_GRPC_ENDPOINT=127.0.0.1:9443`, `NOVUS_AGENT_TLS_SERVER_NAME=localhost`, шляхи до сертифікатів і CA mTLS, `NOVUS_PANEL_JWT_SECRET`, `NOVUS_PTY_TICKET_SECRET`, `NOVUS_LICENSE_ENFORCEMENT=off`, `NOVUS_SSL_MODE`, `NOVUS_MASTER_KEY_BACKEND`, `MODULE_REGISTRY_URL`, `MODULE_REGISTRY_SIGNATURE_KEYS_FILE` і необов’язкова `NOVUS_CLOUDFLARE_KMS_SHARED_SECRET_FILE`.

### `/etc/novus/secrets/novus-id.env` (`0640 root:novus_id`)

Основні змінні, що записуються: `NOVUS_ID_HTTP_ADDR=127.0.0.1:18086`, `NOVUS_ID_ISSUER=https://id.<domain>`, `NOVUS_ID_POSTGRES_DSN`, `NOVUS_ID_SIGNER_FILE=/etc/novus/id-go/active.pem`, `NOVUS_ID_PORTAL_URL=https://<domain>/ru/account`, `NOVUS_ID_PUBLIC_SITE_URL=https://<domain>`.

### `/etc/novus/novus-agent.env` (`0600`)

Основні змінні, що записуються: `NOVUS_AGENT_GRPC_LISTEN=127.0.0.1:9443`, шляхи mTLS, `DOCKER_SOCKET`, `STATE_FILE=/etc/novus/agent.yaml`, `STATE_ENCRYPTION_KEY`, `PANEL_URL`, `SHARED_SECRET`, `NOVUS_AGENT_RESOURCE_PROFILE="standard"`, `NOVUS_AGENT_VFS_POLICY_MODE="scoped_runtime"`.
