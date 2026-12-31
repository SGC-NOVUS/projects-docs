---
id: agent-core-getting-started
cluster: novus-os
category: agent-core-agent-core-getting-started
order: 20
status: active
version: 0.8.1-dev
title: Начало работы с NOVUS Agent
description: Краткое пошаговое руководство по установке, настройке, запуску, проверке
  и сопряжению novus-agent на узле Linux.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/getting-started/README.md
managed_by: sync_private_docs
---
# Начало работы с NOVUS Agent

Это руководство проведёт вас от чистого узла Linux (`amd64` или `arm64`) до работающего сопряжённого `novus-agent`, готового принимать подписанные команды gRPC от `novus-panel`.

> **Примечание:** на основном хосте Control-Plane установщик `novus-installer` автоматически устанавливает и предварительно сопрягает локальный `novus-agent`. Используйте это руководство при подключении **дополнительных удалённых узлов** или при автономной установке демона.

## Предварительные требования

- Хост Linux `amd64` или `arm64` с доступом `root` и `systemd`.
- Демон Docker (`/var/run/docker.sock`) для управления контейнерами и экземплярами.
- Необязательные утилиты хоста в зависимости от включённых функций: `nginx`, `ufw`, `fail2ban-client`, `virsh` (для ВМ libvirt), `mysql`/`mysqldump` (для интентов баз данных), `ping` (пробы мониторинга ICMP), `crontab`.
- Сетевая доступность между `novus-panel` и портом gRPC агента (по умолчанию `9443/tcp`).

## 1. Установите проверенный бинарный файл

```bash
export NOVUS_AGENT_STATE_ENCRYPTION_KEY="$(openssl rand -hex 32)"
export NOVUS_AGENT_GRPC_LISTEN=":9443"
export NOVUS_AGENT_PANEL_URL="https://panel.domain.com"

bash <(curl -fsSL https://github.com/SGC-NOVUS/agent/releases/download/v0.8.1-dev/install-novus-agent.sh)
```

Скрипт скачивает `novus-agent-linux-{amd64,arm64}` и `checksums.txt`, проверяет контрольную сумму SHA-256, устанавливает `/usr/local/bin/novus-agent`, создаёт `/etc/novus/novus-agent.env` (`0600`) и записывает юнит systemd с `Type=notify` / `WatchdogSec=30`.

## 2. Включите mTLS (рекомендуется для промышленной эксплуатации)

Перед запуском демона в промышленной среде подготовьте пакет клиентского CA панели, а также сертификат и ключ сервера в каталоге `/etc/novus/tls/` и задайте в `/etc/novus/novus-agent.env`:

```ini
NOVUS_AGENT_GRPC_CLIENT_CA=/etc/novus/tls/ca.crt
NOVUS_AGENT_TLS_CERT=/etc/novus/tls/agent.crt
NOVUS_AGENT_TLS_KEY=/etc/novus/tls/agent.key
```

Без `NOVUS_AGENT_GRPC_CLIENT_CA` демон `novus-agent` использует серверный TLS 1.3 (при отсутствии сертификата автоматически генерирует и ротирует самоподписанный сертификат).

## 3. Запустите и проверьте

```bash
sudo systemctl enable --now novus-agent
sudo systemctl status novus-agent --no-pager
novus-agent version
curl -sfS http://127.0.0.1:8080/api/v1/health
```

## 4. Выполните сопряжение с `novus-panel`

Сгенерируйте одноразовый токен сопряжения на узле:

```bash
sudo novus-agent generate-pairing-token --ttl-minutes 15
```

Вставьте выведенный токен `npair_<uuidv7>_<b64>` и конечную точку узла (`node1.domain.com:9443`) в **`novus-panel` → Инфраструктура → Узлы → Добавить узел**.

Проверьте состояние сопряжения (только чтение):

```bash
sudo novus-agent pairing-status
```

Подробные сведения приведены в разделах [Развёртывание](../DEPLOYMENT.md), [Сопряжение](../PAIRING.md) и [Конфигурация](../CONFIGURATION.md).
