---
id: agent-core-deployment
cluster: novus-os
category: agent-core-agent-core-operations
order: 60
status: active
version: 0.8.1-dev
title: 'Розгортання, оновлення та робота із systemd'
description: 'Посібник із промислового розгортання novus-agent із перевіркою SHA-256, systemd-юнітом Type=notify, профілями ресурсів, передумовами, чек-листом резервного копіювання та самооновленням UpdateAgent.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/DEPLOYMENT.md
managed_by: sync_private_docs
---
# Розгортання, оновлення та робота із systemd

`novus-agent` запускається від імені `root` на кожному керованому вузлі Linux (`linux/amd64` або `linux/arm64`), оскільки він керує контейнерами Docker, конфігураціями Nginx, UFW, Fail2Ban, віртуальними машинами libvirt, пакетами APT, сервісами systemd та ізольованими постійними томами.

## Передумови для ОС

Встановіть необхідні пакети хоста залежно від підсистем, які ви використовуєте:

- **Базові:** `ca-certificates`, `curl`, `openssl`, `systemd`, `docker.io` (або Docker Engine, що надає `/var/run/docker.sock`)
- **Вебсайти / SSL:** `nginx`, `php-fpm` (для класичних сайтів на хості), `supervisor`
- **Міжмережевий екран / захист від вторгнень:** `ufw`, `fail2ban` (`fail2ban-client`)
- **Перевірки моніторингу:** `ping` (з дозволеним ICMP), DNS-резолвер
- **Операції з базами даних:** `mysql` / `mysqldump` (і/або `psql` / `pg_dump`)
- **Віртуалізація (необов’язково):** `libvirt-clients` (`virsh`)
- **Cron:** `cron` (`crontab`)

## Стандартне встановлення (з перевіркою SHA-256)

Використовуйте скрипт релізу `install-novus-agent.sh` (синхронізований між `dist/install-novus-agent.sh` та `.github/workflows/release-public.yml`):

```bash
export NOVUS_AGENT_STATE_ENCRYPTION_KEY="$(openssl rand -hex 32)"
export NOVUS_AGENT_GRPC_LISTEN=":9443"
export NOVUS_AGENT_HTTP_LISTEN="127.0.0.1:8080"
export NOVUS_AGENT_SSH_LISTEN=":2022"
export NOVUS_AGENT_PANEL_URL="https://panel.domain.com"
export NOVUS_AGENT_VFS_POLICY_MODE="scoped_runtime"

bash <(curl -fsSL https://github.com/SGC-NOVUS/agent/releases/download/v0.8.1-dev/install-novus-agent.sh)
```

Установник перевіряє контрольну суму SHA-256 бінарного файлу за `checksums.txt`, записує `/etc/novus/novus-agent.env` (`0600`) і встановлює захищений юніт `Type=notify`, наведений нижче.

## Промисловий systemd-юніт (`Type=notify` + Watchdog)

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

`novus-agent` надсилає `sd_notify("READY=1")` після прив’язки слухачів і відправляє `WATCHDOG=1` кожні `WATCHDOG_USEC / 2` (`15s` за `WatchdogSec=30`).

### Необов’язковий drop-in файл профілю ресурсів

На хостах, ініціалізованих через `novus-installer`, файл `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf` застосовує обмеження cgroup на основі `NOVUS_AGENT_RESOURCE_PROFILE` в `/etc/novus/novus-agent.env`:

- `tiny`: `MemoryMax=128M`, `CPUQuota=20%`, `TasksMax=1024`
- `standard`: `MemoryMax=256M`, `CPUQuota=40%`, `TasksMax=2048`
- `performance`: `MemoryMax=512M`, `CPUQuota=80%`, `TasksMax=4096`

## Матриця портів і сокетів

| Кінцева точка | Типово | Доступність | Примітки |
| --- | --- | --- | --- |
| gRPC TLS 1.3 / mTLS | `:9443` | Лише довірені IP-адреси панелі | Обмежте доступ через UFW на віддалених вузлах |
| HTTP / WS / перевірки | `127.0.0.1:8080` | Лише loopback | Ніколи не прив’язуйте до `0.0.0.0` |
| SSH лише для SFTP | `:2022` | Необов’язково / обмежений доступ | Вимкніть доступ у міжмережевому екрані, якщо не використовується |
| Виділений HTTPS завантаження VFS | *(вимкнено)* | Публічний HTTPS (або локальний Nginx TLS) | Вимагає усіх 4 змінних `NOVUS_AGENT_UPLOAD_*` |
| IPC через Unix-сокет | `/run/novus/agent.sock` | Localhost (`0660 root:novus-panel`) | Лише `agent.ping` / `ping` / `status` |

## Оновлення та самооновлення `UpdateAgent`

1. **Автоматичне (рекомендовано через панель):** `novus-panel` перевіряє релізи GitHub (`SGC-NOVUS/agent`) і викликає `NovusAgent.UpdateAgent`. Модуль `internal/modules/update_manager/application` завантажує відповідний бінарний файл `linux/{amd64,arm64}`, перевіряє SHA-256 за `checksums.txt`, зберігає резервну копію `.bak` попереднього бінарного файлу для відкату, замінює `/usr/local/bin/novus-agent` і запускає `systemctl restart novus-agent`. Хости, відмінні від Linux або `amd64`/`arm64`, повертають `unsupported_platform`.
2. **Ручне оновлення:** Повторно запустіть `install-novus-agent.sh`, закріплений на цільовому тезі (зі збереженням `/etc/novus/agent.yaml` і `/etc/novus/tls/`), або замініть `/usr/local/bin/novus-agent` після перевірки `sha256sum -c checksums.txt`, а потім виконайте `systemctl restart novus-agent`.

## Ключові файли та чек-лист резервного копіювання

Резервно копіюйте наступні дані на зовнішній хост у зашифрованому вигляді:

- `/etc/novus/agent.yaml` та `NOVUS_AGENT_STATE_ENCRYPTION_KEY`
- `/etc/novus/tls/{ca.crt,agent.crt,agent.key}` (і `ca.key`, якщо на цьому хості зберігається CA)
- `<dirname(state)>/ssh_host_rsa_key` (запобігає попередженням про зміну ключа хоста SSH у клієнтів SFTP)
- `/etc/novus/secrets/novus-license.token` (якщо використовується)
- `/etc/novus/os_lifecycle_policy.json` та `/etc/novus/runtime-vm-quota-policy.json`
- `<dirname(state)>/reinstall-receipts`
