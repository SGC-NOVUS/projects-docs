---
id: agent-core-architecture
cluster: novus-os
category: agent-core-agent-core-architecture
order: 30
status: active
version: 0.8.1-dev
title: Архітектура Agent-Core
description: Внутрішня архітектура novus-agent v0.8.1-dev, включно з бінарними файлами,
  командами CLI, сервісами gRPC, слухачами сумісності, внутрішніми модулями, пакетами
  та життєвим циклом systemd.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/ARCHITECTURE.md
managed_by: sync_private_docs
---
# Архітектура Agent-Core

`novus-agent` (`v0.8.1-dev`) — це статичний бінарний файл Go лише для Linux, який виступає привілейованим **Data-Plane** для NOVUS-OS. Уся конфігурація часу виконання завантажується виключно зі змінних середовища через `internal/config/config.go` (`LoadFromEnv()`) — завантажувача YAML/JSON-конфігурації демона немає (`/etc/novus/agent.yaml` зберігає лише зашифрований стан парування).

## Високорівнева діаграма компонентів

```mermaid
flowchart TB
  Panel["novus-panel (Control-Plane)"] -->|"gRPC TLS 1.3 / mTLS + HMAC-SHA256 (:9443)"| GRPC["internal/grpcserver"]
  Panel -->|"WS Console (/api/servers/{id}/ws)"| HTTP["HTTP/WS Listener (127.0.0.1:8080)"]
  Panel -->|"Signed HTTP Probes (/api/v1/runtime/probes/{kind})"| HTTP
  Browser["Operator Browser (ticket)"] -->|"HTTPS Stream Upload (opt-in)"| Upload["Dedicated Upload HTTPS Listener"]
  Client["SFTP Client"] -->|"SSH/SFTP only (:2022)"| SSH["internal/sshserver"]
  Worker["panel_command_worker (outbound)"] -->|"Pull/ACK"| Panel

  GRPC --> Sec["internal/security (HMAC, Replay, RateLimit, Audit, License)"]
  Sec --> Mods["internal/modules/* (8 modules)"]
  Sec --> Pkgs["pkg/* (Docker, VFS, Nginx, ACME, CloudVFS, SiteBackup, Supervisor, Matrix)"]
  Local["Local tooling"] -->|"Unix IPC (/run/novus/agent.sock)"| IPC["agent.ping / ping / status only"]
```

## Бінарні файли та команди CLI

### 1. `novus-agent` (`main.go`, Cobra CLI)

У разі виклику без підкоманди за замовчуванням запускається `daemon`.

| Команда | Прапорці | Поведінка |
| --- | --- | --- |
| `daemon` *(за замовчуванням)* | — | Запускає сервер gRPC, планувальник, сервер HTTP/WS/проб, Unix IPC-сокет, сервер SFTP, `panel_command_worker`, опціональний HTTPS-слухач завантаження VFS та цикл `sd_notify` / watchdog |
| `generate-pairing-token` | `--ttl-minutes <int>` (за замовчуванням із `NOVUS_AGENT_PAIRING_TOKEN_TTL_MINUTES`, резервне значення `15`) | Виводить одноразовий токен `npair_<uuidv7>_<b64>` у stdout; друкує `agent_uuid`, `expires_at` і `ttl` у stderr |
| `pairing-status` | — | JSON лише для читання: `{"agent_uuid","panel_uuid","paired"}` |
| `version` | — | Виводить `novus-agent <buildinfo.Version>` |

### 2. `novus-grpc-probe` (`cmd/novus-grpc-probe/main.go`)

Автономна діагностична CLI-утиліта для перевірки підключення gRPC, mTLS, підпису HMAC-SHA256, телеметрії, використання мережі та дельт трафіку WAN.

Прапорці: `-endpoint` (`NOVUS_AGENT_GRPC_ENDPOINT`, за замовчуванням `127.0.0.1:9443`), `-panel-uuid` (`NOVUS_PANEL_UUID`), `-master-secret` (`AGENT_SHARED_SECRET`), `-node-uuid` (`NOVUS_LOCAL_AGENT_ID`, за замовчуванням `local`), `-mode` (`telemetry|network-usage|wan-deltas|all`, за замовчуванням `telemetry`), `-timeout` (`8`s), `-insecure` (`true`), `-tls-ca`, `-tls-server-name`, `-tls-client-cert`, `-tls-client-key`, `-since`, `-cycle-start`, `-cycle-end`, `-iface`.

## Зареєстровані транспорти

| Транспорт | Прив'язка за замовчуванням | Автентифікація / Межа |
| --- | --- | --- |
| **gRPC (`novus.agent.v1`)** | `:9443` | Обов'язковий TLS 1.3 (`MinVersion: tls.VersionTLS13` як для mTLS, так і для резервного шляху). mTLS із клієнтським CA примусово застосовується за заданої змінної `NOVUS_AGENT_GRPC_CLIENT_CA`. Для привілейованих RPC застосовуються HMAC-SHA256 + часове вікно 15 с + Replay Guard + обмеження частоти (`600/min`, сплеск `120`). |
| **gRPC Health (`grpc.health.v1.Health`)** | `:9443` | Виняток без підпису; повертає `SERVING` для `""`, а також для зареєстрованих імен сервісів і застарілих псевдонімів. |
| **HTTP / WebSocket** | `127.0.0.1:8080` | `GET /api/v1/health`, `/api/servers/{id}/ws` (із перевіркою Origin та прив'язкою контексту JWT), підписаний `POST /api/v1/runtime/probes/{kind}` (`http`, `tcp`, `ping`, `dns`, `a2s`, ліміт 64 КіБ). Застарілі маршрути `/ipc`, `/api/v1/ipc`, `/api/v1/web/ipc`, `/api/v1/web/ssl/certificates*`, `/api/v1/vfs/cloud/stream` повертають `410 Gone` (`legacy_ipc_removed`). |
| **Виділений HTTPS VFS Upload** | вимкнено (opt-in) | Вмикається лише за налаштування всіх 4 змінних `NOVUS_AGENT_UPLOAD_*`. Обслуговує `POST /api/v1/vfs/stream-upload` виключно поверх TLS; таймаут коректного завершення — 5 с. |
| **Unix Socket IPC** | `/run/novus/agent.sock` | Каталог `0750`, сокет `0660 root:<NOVUS_AGENT_IPC_GROUP>` (відхиляє `www-data`; відкочується до `0600`). Необроблений JSON IPC дозволяє лише `agent.ping`, `ping`, `status`; усе інше заборонено. |
| **SSH / SFTP** | `:2022` | Автоматично генерує та підтримує ключ хоста RSA-2048 із правами `0600` за шляхом `<dirname(state)>/ssh_host_rsa_key` (або `NOVUS_AGENT_SSH_HOST_KEY_FILE`). `handleSession` приймає **лише підсистему SFTP** (без shell та exec). |
| **`panel_command_worker`** | вихідний | Вмикається за наявності `NOVUS_AGENT_PANEL_URL` і (`NOVUS_AGENT_PANEL_TOKEN` або спільного секрету). Забирає та підтверджує задачі `scheduler.task.execute`, `backup.dispatch` (`backup.dispatch.durable.v1`) і `monitoring.probe.execute`. |

## Сервіси gRPC (5 сервісів, 143 Proto RPC)

| Сервіс | Файл Proto | Реалізовано / Усього | Примітки |
| --- | --- | ---: | --- |
| `NovusAgent` | `proto/novus.proto` | 31 / 31 | Телеметрія, життєвий цикл ОС, знімки стану, Ubuntu Pro, білінг WAN, Docker, PTY, парування, самооновлення, `ExecuteWebsiteIntent`, артефакти БД |
| `InstanceService` | `proto/novus.proto` | 24 / 24 | Створення/встановлення/перевстановлення, квитанції Preserving Reinstall, життєвий цикл міжвузлового перенесення, перевірка та виділення портів |
| `BackupService` | `proto/novus.proto` | 4 / 4 | RPC оркестрації резервного копіювання |
| `NovusRuntimeSurface` | `proto/novus_runtime_surface.proto` | 78 / 78 | Інвентаризація, розміщення та диспетчеризація у федерації, наміри та блок-лист портів, ВМ libvirt, Compose, VFS, ContainerFS, метадані SSL, контейнери й образи |
| `NovusFileSystem` | `proto/novus_fs.proto` | **1 / 6** | Зареєстрований та оголошений у health, але реалізований лише `ReadFileStream`; решта 5 RPC повертають `Unimplemented` |

Повну таблицю наведено в [довіднику gRPC RPC та підписаних намірів](REFERENCE_RPC_AND_INTENTS.md).

## Внутрішні модулі (`internal/modules/`)

8 діючих прикладних модулів:

1. **`backup_orchestration/application`** — координація виконання резервного копіювання.
2. **`instance_lifecycle/application`** — створення, Preserving Reinstall (із довговічними квитанціями в `<dirname(state)>/reinstall-receipts`) та етапи міжвузлового перенесення екземплярів.
3. **`network`** — `traffic_collector`, `wan_detector`, `wan_history`.
4. **`novusagent/application`** — базові допоміжні компоненти застосунку агента.
5. **`os_lifecycle/application`** — оновлення APT, великі оновлення дистрибутива, знімки стану, пакети, середовища виконання, стан обслуговування, Ubuntu Pro, перезавантаження, політика (`/etc/novus/os_lifecycle_policy.json`).
6. **`runtime_surface/application`** — інвентаризація та libvirt, виявлення/керування Compose, розміщення та диспетчеризація у федерації, наміри й блок-лист мережевих портів, CRUD/знімки/квоти/метадані консолі ВМ.
7. **`transport_websocket_console/application`** — оркестрація сесій WebSocket-консолі.
8. **`update_manager/application`** — самооновлення з релізів `SGC-NOVUS/agent` із перевіркою SHA-256 `checksums.txt`, відкатом `.bak` і виконанням `systemctl restart novus-agent` (лише `linux/amd64` та `linux/arm64`).

## Спільні пакети (`pkg/`)

- **`pkg/acme`** — демон автоматичного подовження сертифікатів кожні 12 год і підтримка перевірки Cloudflare DNS challenge.
- **`pkg/cloudvfs`** — фрагментоване хмарне резервне копіювання, ізольований Restore Drill, OAuth (`NOVUS_ID_ISSUER`, `NOVUS_ID_OAUTH_CLIENT_ID`), дзеркало локального сховища (`/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS`).
- **`pkg/docker`** — CRUD контейнерів, журнали, tar FS, встановлення матриць, розподільник портів, перевстановлення, перенесення (за замовчуванням `OTEL_SDK_DISABLED=true`).
- **`pkg/logs`** — допоміжні засоби збору журналів.
- **`pkg/matrix`** — розгортач шаблонів матриць.
- **`pkg/nginx`** — **24 пресети**, **4 шаблони**, **3 HTML-ресурси помилок**, сторожовий таймер PHP-FPM і `conflicts.go` (захист від конфліктів `server_name`, `default_server`, `limit_req_zone`).
- **`pkg/sitebackup`** — резервне копіювання та відновлення сайтів на хості, перемикання webroot.
- **`pkg/supervisor`** — керування програмами Supervisor та віртуальними середовищами venv.
- **`pkg/vfs`** — перетворювач режимів `scoped_runtime` і `host_admin`, захищений від симлінків `resolvePath()`, сесії фрагментованого завантаження (TTL 2 год), захищене розпакування архівів.

## Безпека та середовище PTY

- **Дозволені оболонки за замовчуванням (`config.go:143`, 10 шляхів):** `/bin/bash`, `/bin/sh`, `/usr/bin/bash`, `/usr/bin/sh`, `/bin/zsh`, `/usr/bin/zsh`, `/bin/dash`, `/usr/bin/dash`, `/bin/ash`, `/usr/bin/ash`.
- **Очищене середовище хоста, що передається в PTY (`sanitizedPTYEnv()`):** `PATH`, `HOME`, `TERM`, `LANG`, `USER`, `LOGNAME` (мінімальний білий список).
- **Шлях до журналу сесій:** `/var/log/novus/containers/{id}/{timestamp}.log`.

## Інтеграція із systemd (`sd_notify`)

`internal/grpcserver/server.go` надсилає `READY=1` після прив'язки слухачів, посилає сигнали `WATCHDOG=1` з періодом, що дорівнює половині `WATCHDOG_USEC` (резервне значення 30 с), і підтримує коректне завершення роботи (`STOPPING=1`). Використовуйте `Type=notify` та `WatchdogSec=30` у юнітах systemd (як генерується у `dist/install-novus-agent.sh` та `release-public.yml`).
