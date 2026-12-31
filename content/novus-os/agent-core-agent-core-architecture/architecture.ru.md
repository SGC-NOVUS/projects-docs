---
id: agent-core-architecture
cluster: novus-os
category: agent-core-agent-core-architecture
order: 30
status: active
version: 0.8.1-dev
title: Архитектура Agent-Core
description: Внутренняя архитектура novus-agent v0.8.1-dev, включая бинарные файлы,
  команды CLI, сервисы gRPC, слушатели совместимости, внутренние модули, пакеты
  и жизненный цикл systemd.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/ARCHITECTURE.md
managed_by: sync_private_docs
---
# Архитектура Agent-Core

`novus-agent` (`v0.8.1-dev`) — это статический бинарный файл Go только для Linux, выступающий привилегированным **Data-Plane** для NOVUS-OS. Вся конфигурация времени выполнения загружается исключительно из переменных окружения через `internal/config/config.go` (`LoadFromEnv()`) — загрузчик YAML/JSON-конфигурации демона отсутствует (`/etc/novus/agent.yaml` хранит только зашифрованное состояние сопряжения).

## Высокоуровневая диаграмма компонентов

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

## Бинарные файлы и команды CLI

### 1. `novus-agent` (`main.go`, Cobra CLI)

При вызове без подкоманды по умолчанию запускается `daemon`.

| Команда | Флаги | Поведение |
| --- | --- | --- |
| `daemon` *(по умолчанию)* | — | Запускает сервер gRPC, планировщик, сервер HTTP/WS/проб, Unix IPC-сокет, сервер SFTP, `panel_command_worker`, опциональный HTTPS-слушатель загрузки VFS и цикл `sd_notify` / watchdog |
| `generate-pairing-token` | `--ttl-minutes <int>` (по умолчанию из `NOVUS_AGENT_PAIRING_TOKEN_TTL_MINUTES`, резервное значение `15`) | Выводит одноразовый токен `npair_<uuidv7>_<b64>` в stdout; печатает `agent_uuid`, `expires_at` и `ttl` в stderr |
| `pairing-status` | — | JSON только для чтения: `{"agent_uuid","panel_uuid","paired"}` |
| `version` | — | Выводит `novus-agent <buildinfo.Version>` |

### 2. `novus-grpc-probe` (`cmd/novus-grpc-probe/main.go`)

Автономная диагностическая CLI-утилита для проверки подключения gRPC, mTLS, подписи HMAC-SHA256, телеметрии, использования сети и дельт трафика WAN.

Флаги: `-endpoint` (`NOVUS_AGENT_GRPC_ENDPOINT`, по умолчанию `127.0.0.1:9443`), `-panel-uuid` (`NOVUS_PANEL_UUID`), `-master-secret` (`AGENT_SHARED_SECRET`), `-node-uuid` (`NOVUS_LOCAL_AGENT_ID`, по умолчанию `local`), `-mode` (`telemetry|network-usage|wan-deltas|all`, по умолчанию `telemetry`), `-timeout` (`8`s), `-insecure` (`true`), `-tls-ca`, `-tls-server-name`, `-tls-client-cert`, `-tls-client-key`, `-since`, `-cycle-start`, `-cycle-end`, `-iface`.

## Зарегистрированные транспорты

| Транспорт | Привязка по умолчанию | Аутентификация / Граница |
| --- | --- | --- |
| **gRPC (`novus.agent.v1`)** | `:9443` | Обязательный TLS 1.3 (`MinVersion: tls.VersionTLS13` как для mTLS, так и для резервного пути). mTLS с клиентским CA принудительно применяется при заданной переменной `NOVUS_AGENT_GRPC_CLIENT_CA`. Для привилегированных RPC применяются HMAC-SHA256 + временное окно 15 с + Replay Guard + ограничение частоты (`600/min`, всплеск `120`). |
| **gRPC Health (`grpc.health.v1.Health`)** | `:9443` | Исключение без подписи; возвращает `SERVING` для `""`, а также для зарегистрированных имён сервисов и устаревших псевдонимов. |
| **HTTP / WebSocket** | `127.0.0.1:8080` | `GET /api/v1/health`, `/api/servers/{id}/ws` (с проверкой Origin и привязкой контекста JWT), подписанный `POST /api/v1/runtime/probes/{kind}` (`http`, `tcp`, `ping`, `dns`, `a2s`, лимит 64 КиБ). Устаревшие маршруты `/ipc`, `/api/v1/ipc`, `/api/v1/web/ipc`, `/api/v1/web/ssl/certificates*`, `/api/v1/vfs/cloud/stream` возвращают `410 Gone` (`legacy_ipc_removed`). |
| **Выделенный HTTPS VFS Upload** | отключён (opt-in) | Включается только при настройке всех 4 переменных `NOVUS_AGENT_UPLOAD_*`. Обслуживает `POST /api/v1/vfs/stream-upload` исключительно поверх TLS; таймаут корректного завершения — 5 с. |
| **Unix Socket IPC** | `/run/novus/agent.sock` | Каталог `0750`, сокет `0660 root:<NOVUS_AGENT_IPC_GROUP>` (отклоняет `www-data`; откатывается к `0600`). Необработанный JSON IPC разрешает только `agent.ping`, `ping`, `status`; всё остальное запрещено. |
| **SSH / SFTP** | `:2022` | Автоматически генерирует и поддерживает ключ хоста RSA-2048 с правами `0600` по пути `<dirname(state)>/ssh_host_rsa_key` (или `NOVUS_AGENT_SSH_HOST_KEY_FILE`). `handleSession` принимает **только подсистему SFTP** (без shell и exec). |
| **`panel_command_worker`** | исходящий | Включается при наличии `NOVUS_AGENT_PANEL_URL` и (`NOVUS_AGENT_PANEL_TOKEN` или общего секрета). Забирает и подтверждает задачи `scheduler.task.execute`, `backup.dispatch` (`backup.dispatch.durable.v1`) и `monitoring.probe.execute`. |

## Сервисы gRPC (5 сервисов, 143 Proto RPC)

| Сервис | Файл Proto | Реализовано / Всего | Примечания |
| --- | --- | ---: | --- |
| `NovusAgent` | `proto/novus.proto` | 31 / 31 | Телеметрия, жизненный цикл ОС, снимки состояния, Ubuntu Pro, биллинг WAN, Docker, PTY, сопряжение, самообновление, `ExecuteWebsiteIntent`, артефакты БД |
| `InstanceService` | `proto/novus.proto` | 24 / 24 | Создание/установка/переустановка, квитанции Preserving Reinstall, жизненный цикл межузлового переноса, проверка и выделение портов |
| `BackupService` | `proto/novus.proto` | 4 / 4 | RPC оркестрации резервного копирования |
| `NovusRuntimeSurface` | `proto/novus_runtime_surface.proto` | 78 / 78 | Инвентаризация, размещение и диспетчеризация в федерации, намерения и блок-лист портов, ВМ libvirt, Compose, VFS, ContainerFS, метаданные SSL, контейнеры и образы |
| `NovusFileSystem` | `proto/novus_fs.proto` | **1 / 6** | Зарегистрирован и объявлен в health, но реализован только `ReadFileStream`; остальные 5 RPC возвращают `Unimplemented` |

Полная таблица приведена в [справочнике gRPC RPC и подписанных намерений](REFERENCE_RPC_AND_INTENTS.md).

## Внутренние модули (`internal/modules/`)

8 действующих прикладных модулей:

1. **`backup_orchestration/application`** — координация выполнения резервного копирования.
2. **`instance_lifecycle/application`** — создание, Preserving Reinstall (с долговечными квитанциями в `<dirname(state)>/reinstall-receipts`) и этапы межузлового переноса экземпляров.
3. **`network`** — `traffic_collector`, `wan_detector`, `wan_history`.
4. **`novusagent/application`** — базовые вспомогательные компоненты приложения агента.
5. **`os_lifecycle/application`** — обновления APT, крупные обновления дистрибутива, снимки состояния, пакеты, среды выполнения, состояние обслуживания, Ubuntu Pro, перезагрузка, политика (`/etc/novus/os_lifecycle_policy.json`).
6. **`runtime_surface/application`** — инвентаризация и libvirt, обнаружение/управление Compose, размещение и диспетчеризация в федерации, намерения и блок-лист сетевых портов, CRUD/снимки/квоты/метаданные консоли ВМ.
7. **`transport_websocket_console/application`** — оркестрация сессий WebSocket-консоли.
8. **`update_manager/application`** — самообновление из релизов `SGC-NOVUS/agent` с проверкой SHA-256 `checksums.txt`, откатом `.bak` и выполнением `systemctl restart novus-agent` (только `linux/amd64` и `linux/arm64`).

## Общие пакеты (`pkg/`)

- **`pkg/acme`** — демон автоматического продления сертификатов каждые 12 ч и поддержка проверки Cloudflare DNS challenge.
- **`pkg/cloudvfs`** — фрагментированное облачное резервное копирование, изолированный Restore Drill, OAuth (`NOVUS_ID_ISSUER`, `NOVUS_ID_OAUTH_CLIENT_ID`), зеркало локального хранилища (`/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS`).
- **`pkg/docker`** — CRUD контейнеров, журналы, tar FS, установка матриц, распределитель портов, переустановка, перенос (по умолчанию `OTEL_SDK_DISABLED=true`).
- **`pkg/logs`** — вспомогательные средства сбора журналов.
- **`pkg/matrix`** — развёртыватель шаблонов матриц.
- **`pkg/nginx`** — **24 пресета**, **4 шаблона**, **3 HTML-ресурса ошибок**, сторожевой таймер PHP-FPM и `conflicts.go` (защита от конфликтов `server_name`, `default_server`, `limit_req_zone`).
- **`pkg/sitebackup`** — резервное копирование и восстановление сайтов на хосте, переключение webroot.
- **`pkg/supervisor`** — управление программами Supervisor и виртуальными окружениями venv.
- **`pkg/vfs`** — преобразователь режимов `scoped_runtime` и `host_admin`, защищённый от симлинков `resolvePath()`, сессии фрагментированной загрузки (TTL 2 ч), защищённая распаковка архивов.

## Безопасность и окружение PTY

- **Разрешённые оболочки по умолчанию (`config.go:143`, 10 путей):** `/bin/bash`, `/bin/sh`, `/usr/bin/bash`, `/usr/bin/sh`, `/bin/zsh`, `/usr/bin/zsh`, `/bin/dash`, `/usr/bin/dash`, `/bin/ash`, `/usr/bin/ash`.
- **Очищенное окружение хоста, передаваемое в PTY (`sanitizedPTYEnv()`):** `PATH`, `HOME`, `TERM`, `LANG`, `USER`, `LOGNAME` (минимальный белый список).
- **Путь к журналу сессий:** `/var/log/novus/containers/{id}/{timestamp}.log`.

## Интеграция с systemd (`sd_notify`)

`internal/grpcserver/server.go` отправляет `READY=1` после привязки слушателей, посылает сигналы `WATCHDOG=1` с периодом, равным половине `WATCHDOG_USEC` (резервное значение 30 с), и поддерживает корректное завершение работы (`STOPPING=1`). Используйте `Type=notify` и `WatchdogSec=30` в юнитах systemd (как генерируется в `dist/install-novus-agent.sh` и `release-public.yml`).
