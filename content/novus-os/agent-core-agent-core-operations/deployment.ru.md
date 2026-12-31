---
id: agent-core-deployment
cluster: novus-os
category: agent-core-agent-core-operations
order: 60
status: active
version: 0.8.1-dev
title: 'Развёртывание, обновления и работа с systemd'
description: 'Руководство по промышленному развёртыванию novus-agent с проверкой SHA-256, systemd-юнитом Type=notify, профилями ресурсов, перечнем предпосылок, чек-листом резервного копирования и самообновлением UpdateAgent.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/DEPLOYMENT.md
managed_by: sync_private_docs
---
# Развёртывание, обновления и работа с systemd

`novus-agent` запускается от имени `root` на каждом управляемом узле Linux (`linux/amd64` или `linux/arm64`), поскольку он управляет контейнерами Docker, конфигурациями Nginx, UFW, Fail2Ban, виртуальными машинами libvirt, пакетами APT, сервисами systemd и изолированными постоянными томами.

## Требования к ОС

Установите необходимые пакеты на хосте в зависимости от используемых подсистем:

- **Базовые:** `ca-certificates`, `curl`, `openssl`, `systemd`, `docker.io` (или Docker Engine, предоставляющий `/var/run/docker.sock`)
- **Веб-сайты / SSL:** `nginx`, `php-fpm` (для классических сайтов на хосте), `supervisor`
- **Межсетевой экран / защита от вторжений:** `ufw`, `fail2ban` (`fail2ban-client`)
- **Проверки мониторинга:** `ping` (с разрешённым ICMP), DNS-резолвер
- **Операции с базами данных:** `mysql` / `mysqldump` (и/или `psql` / `pg_dump`)
- **Виртуализация (необязательно):** `libvirt-clients` (`virsh`)
- **Cron:** `cron` (`crontab`)

## Стандартная установка (с проверкой SHA-256)

Используйте скрипт релиза `install-novus-agent.sh` (синхронизированный между `dist/install-novus-agent.sh` и `.github/workflows/release-public.yml`):

```bash
export NOVUS_AGENT_STATE_ENCRYPTION_KEY="$(openssl rand -hex 32)"
export NOVUS_AGENT_GRPC_LISTEN=":9443"
export NOVUS_AGENT_HTTP_LISTEN="127.0.0.1:8080"
export NOVUS_AGENT_SSH_LISTEN=":2022"
export NOVUS_AGENT_PANEL_URL="https://panel.domain.com"
export NOVUS_AGENT_VFS_POLICY_MODE="scoped_runtime"

bash <(curl -fsSL https://github.com/SGC-NOVUS/agent/releases/download/v0.8.1-dev/install-novus-agent.sh)
```

Установщик проверяет контрольную сумму SHA-256 бинарного файла по `checksums.txt`, записывает `/etc/novus/novus-agent.env` (`0600`) и устанавливает защищённый юнит `Type=notify`, приведённый ниже.

## Промышленный systemd-юнит (`Type=notify` + Watchdog)

```ini
[Unit]
Description=NOVUS Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
WatchdogSec=30
EnvironmentFile=-/etc/novus/novus-agent.env
ExecStart=/usr/local/bin/novus-agent daemon
Restart=always
RestartSec=3
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
```

`novus-agent` отправляет `sd_notify("READY=1")` после привязки слушателей и посылает `WATCHDOG=1` каждые `WATCHDOG_USEC / 2` (`15s` при `WatchdogSec=30`).

### Необязательный drop-in файл профиля ресурсов

На хостах, подготовленных с помощью `novus-installer`, файл `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf` применяет ограничения cgroup на основе значения `NOVUS_AGENT_RESOURCE_PROFILE` в `/etc/novus/novus-agent.env`:

- `tiny`: `MemoryMax=128M`, `CPUQuota=20%`, `TasksMax=1024`
- `standard`: `MemoryMax=256M`, `CPUQuota=40%`, `TasksMax=2048`
- `performance`: `MemoryMax=512M`, `CPUQuota=80%`, `TasksMax=4096`

## Матрица портов и сокетов

| Конечная точка | По умолчанию | Доступность | Примечания |
| --- | --- | --- | --- |
| gRPC TLS 1.3 / mTLS | `:9443` | Только доверенные IP-адреса панели | Ограничьте доступ через UFW на удалённых узлах |
| HTTP / WS / проверки | `127.0.0.1:8080` | Только loopback | Никогда не привязывайте к `0.0.0.0` |
| SSH только для SFTP | `:2022` | Необязательно / ограниченный доступ | Закройте в межсетевом экране, если не используется |
| Выделенный HTTPS загрузки VFS | *(отключён)* | Публичный HTTPS (или локальный Nginx TLS) | Требует задания всех 4 переменных `NOVUS_AGENT_UPLOAD_*` |
| IPC через Unix-сокет | `/run/novus/agent.sock` | Localhost (`0660 root:novus-panel`) | Только `agent.ping` / `ping` / `status` |

## Обновления и самообновление `UpdateAgent`

1. **Автоматическое (рекомендуется через панель):** `novus-panel` проверяет релизы GitHub (`SGC-NOVUS/agent`) и вызывает `NovusAgent.UpdateAgent`. Модуль `internal/modules/update_manager/application` загружает подходящий бинарный файл `linux/{amd64,arm64}`, проверяет SHA-256 по `checksums.txt`, сохраняет резервную копию `.bak` предыдущего бинарного файла для отката, заменяет `/usr/local/bin/novus-agent` и запускает `systemctl restart novus-agent`. На хостах не под управлением Linux или с архитектурой, отличной от `amd64`/`arm64`, возвращается `unsupported_platform`.
2. **Ручное обновление:** Повторно запустите `install-novus-agent.sh` с фиксацией нужного тега (сохраняя `/etc/novus/agent.yaml` и `/etc/novus/tls/`) либо замените `/usr/local/bin/novus-agent` после проверки `sha256sum -c checksums.txt`, затем выполните `systemctl restart novus-agent`.

## Ключевые файлы и чек-лист резервного копирования

Выполняйте зашифрованное резервное копирование следующих данных на внешний хост:

- `/etc/novus/agent.yaml` и `NOVUS_AGENT_STATE_ENCRYPTION_KEY`
- `/etc/novus/tls/{ca.crt,agent.crt,agent.key}` (и `ca.key`, если на этом хосте хранится CA)
- `<dirname(state)>/ssh_host_rsa_key` (предотвращает предупреждения о смене ключа хоста SSH у клиентов SFTP)
- `/etc/novus/secrets/novus-license.token` (если используется)
- `/etc/novus/os_lifecycle_policy.json` и `/etc/novus/runtime-vm-quota-policy.json`
- `<dirname(state)>/reinstall-receipts`
