---
id: agent-core-getting-started
cluster: novus-os
category: agent-core-agent-core-getting-started
order: 20
status: active
version: 0.8.1-dev
title: Початок роботи з NOVUS Agent
description: Короткий покроковий шлях до встановлення, налаштування, запуску, перевірки
  та сполучення novus-agent на вузлі Linux.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/getting-started/README.md
managed_by: sync_private_docs
---
# Початок роботи з NOVUS Agent

Цей посібник проведе вас від чистого вузла Linux (`amd64` або `arm64`) до запущеного, сполученого `novus-agent`, готового приймати підписані команди gRPC від `novus-panel`.

> **Примітка:** на основному хості Control-Plane інсталятор `novus-installer` автоматично встановлює та попередньо сполучає локальний `novus-agent`. Використовуйте цей посібник для підключення **додаткових віддалених вузлів** або автономного встановлення демона.

## Передумови

- Хост Linux `amd64` або `arm64` із доступом `root` і `systemd`.
- Демон Docker (`/var/run/docker.sock`) для керування контейнерами й екземплярами.
- Необов’язкові утиліти хоста залежно від увімкнених функцій: `nginx`, `ufw`, `fail2ban-client`, `virsh` (для ВМ libvirt), `mysql`/`mysqldump` (для інтентів баз даних), `ping` (проби моніторингу ICMP), `crontab`.
- Мережева доступність між `novus-panel` і портом gRPC агента (за замовчуванням `9443/tcp`).

## 1. Встановіть перевірений бінарний файл

```bash
export NOVUS_AGENT_STATE_ENCRYPTION_KEY="$(openssl rand -hex 32)"
export NOVUS_AGENT_GRPC_LISTEN=":9443"
export NOVUS_AGENT_PANEL_URL="https://panel.domain.com"

bash <(curl -fsSL https://github.com/SGC-NOVUS/agent/releases/download/v0.8.1-dev/install-novus-agent.sh)
```

Скрипт завантажує `novus-agent-linux-{amd64,arm64}` і `checksums.txt`, перевіряє контрольну суму SHA-256, встановлює `/usr/local/bin/novus-agent`, створює `/etc/novus/novus-agent.env` (`0600`) і записує юніт systemd із `Type=notify` / `WatchdogSec=30`.

## 2. Увімкніть mTLS (рекомендовано для промислової експлуатації)

Перед запуском демона в промисловому середовищі підготуйте пакет клієнтського CA панелі, а також сертифікат і ключ сервера в каталозі `/etc/novus/tls/` та задайте в `/etc/novus/novus-agent.env`:

```ini
NOVUS_AGENT_GRPC_CLIENT_CA=/etc/novus/tls/ca.crt
NOVUS_AGENT_TLS_CERT=/etc/novus/tls/agent.crt
NOVUS_AGENT_TLS_KEY=/etc/novus/tls/agent.key
```

Без `NOVUS_AGENT_GRPC_CLIENT_CA` демон `novus-agent` використовує серверний TLS 1.3 (за відсутності сертифіката автоматично генерує та ротує самопідписаний сертифікат).

## 3. Запустіть і перевірте

```bash
sudo systemctl enable --now novus-agent
sudo systemctl status novus-agent --no-pager
novus-agent version
curl -sfS http://127.0.0.1:8080/api/v1/health
```

## 4. Виконайте сполучення з `novus-panel`

Згенеруйте одноразовий токен сполучення на вузлі:

```bash
sudo novus-agent generate-pairing-token --ttl-minutes 15
```

Вставте виведений токен `npair_<uuidv7>_<b64>` і кінцеву точку вузла (`node1.domain.com:9443`) у **`novus-panel` → Інфраструктура → Вузли → Додати вузол**.

Перевірте стан сполучення (лише читання):

```bash
sudo novus-agent pairing-status
```

Докладніше дивіться в розділах [Розгортання](../DEPLOYMENT.md), [Сполучення](../PAIRING.md) та [Конфігурація](../CONFIGURATION.md).
