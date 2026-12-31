---
id: operator-runbook-nodes
cluster: novus-os
category: panel-core-panel-core-operators
order: 30
status: active
version: 0.12.1-dev
title: "Ранбук — сполучення агентів, mTLS та оновлення"
description: "Експлуатаційний ранбук для підключення віддалених вузлів novus-agent, увімкнення mTLS, запечатування облікових даних gRPC вузлів, перевірки релізів GitHub і запуску UpdateAgent."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/nodes-and-agent-updates.md
managed_by: sync_private_docs
---
# Ранбук: сполучення агентів, mTLS та оновлення

- **Передумови:** віддалений вузол Linux `amd64`/`arm64` зі встановленим `novus-agent` (див. `agent-core/docs/DEPLOYMENT.md`), доступність TCP `9443` з боку `novus-panel`, синхронізація NTP (`±15s`).
- **Ризик:** середній — оновлення агента ненадовго перезапускає `novus-agent` (наявні контейнери продовжують працювати).

## 1. Увімкнення mTLS та генерація токена сполучення (на вузлі)

```bash
# Verify /etc/novus/novus-agent.env includes NOVUS_AGENT_GRPC_CLIENT_CA, cert, and key
sudo systemctl status novus-agent --no-pager
sudo novus-agent generate-pairing-token --ttl-minutes 15
```

## 2. Реєстрація та запечатування вузла в панелі

1. Відкрийте **Infrastructure → Nodes → Add Node**.
2. Вкажіть ім'я хоста (`node2.domain.com`), порт (`9443`), ім'я сервера TLS та одноразовий токен `npair_...`.
3. Переконайтеся, що вузол переходить у стан `online` і відповідає на опитування телеметрії (`agent_healthcheck_tick`).
4. Перевірте й запечатайте облікові дані вузла під час міграції або імпорту застарілих вузлів:

```bash
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel audit-node-credentials
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel seal-node-grpc-secrets --apply
```

## 3. Оновлення агентів (`UpdateAgent`, `2674232`)

1. Відкрийте **Infrastructure → Nodes**, виберіть вузол і натисніть **Check for Updates** (запитує релізи GitHub `SGC-NOVUS/agent`).
2. Перевірте сумісність із вашою версією `panel-core` (наразі `0.12.1-dev` ↔ `agent-core` `v0.8.1-dev`).
3. Натисніть **Update Agent**. `novus-agent` завантажує бінарний файл і `checksums.txt`, перевіряє SHA-256, створює резервну копію `.bak` для відкату, замінює `/usr/local/bin/novus-agent` і перезапускає `novus-agent`.

## 4. Перевірка

```bash
sudo novus-agent version
sudo novus-agent pairing-status
```

Перевірте стан вузла в розділі **Infrastructure → Nodes** (`online`, актуальна мітка часу телеметрії).

## 5. Відкат

Якщо агент після оновлення не виходить у мережу, підключіться до вузла через SSH, відновіть `/usr/local/bin/novus-agent.bak` у `/usr/local/bin/novus-agent`, перевірте права `0755` та виконайте `systemctl restart novus-agent`.
