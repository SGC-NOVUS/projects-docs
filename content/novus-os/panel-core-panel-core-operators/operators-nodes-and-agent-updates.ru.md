---
id: operator-runbook-nodes
cluster: novus-os
category: panel-core-panel-core-operators
order: 30
status: active
version: 0.12.1-dev
title: "Ранбук — сопряжение агентов, mTLS и обновления"
description: "Эксплуатационный ранбук для подключения удаленных узлов novus-agent, включения mTLS, запечатывания учетных данных gRPC узлов, проверки релизов GitHub и запуска UpdateAgent."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/nodes-and-agent-updates.md
managed_by: sync_private_docs
---
# Ранбук: сопряжение агентов, mTLS и обновления

- **Предварительные требования:** удаленный узел Linux `amd64`/`arm64` с установленным `novus-agent` (см. `agent-core/docs/DEPLOYMENT.md`), доступность TCP `9443` со стороны `novus-panel`, синхронизация NTP (`±15s`).
- **Риск:** средний — обновление агента ненадолго перезапускает `novus-agent` (существующие контейнеры продолжают работать).

## 1. Включение mTLS и генерация токена сопряжения (на узле)

```bash
# Verify /etc/novus/novus-agent.env includes NOVUS_AGENT_GRPC_CLIENT_CA, cert, and key
sudo systemctl status novus-agent --no-pager
sudo novus-agent generate-pairing-token --ttl-minutes 15
```

## 2. Регистрация и запечатывание узла в панели

1. Откройте **Infrastructure → Nodes → Add Node**.
2. Укажите имя хоста (`node2.domain.com`), порт (`9443`), имя сервера TLS и одноразовый токен `npair_...`.
3. Убедитесь, что узел переходит в состояние `online` и отвечает на опрос телеметрии (`agent_healthcheck_tick`).
4. Проверьте и запечатайте учетные данные узла при миграции или импорте устаревших узлов:

```bash
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel audit-node-credentials
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel seal-node-grpc-secrets --apply
```

## 3. Обновление агентов (`UpdateAgent`, `2674232`)

1. Откройте **Infrastructure → Nodes**, выберите узел и нажмите **Check for Updates** (запрашивает релизы GitHub `SGC-NOVUS/agent`).
2. Проверьте совместимость с вашей версией `panel-core` (в настоящее время `0.12.1-dev` ↔ `agent-core` `v0.8.1-dev`).
3. Нажмите **Update Agent**. `novus-agent` скачивает бинарный файл и `checksums.txt`, проверяет SHA-256, создает резервную копию `.bak` для отката, заменяет `/usr/local/bin/novus-agent` и перезапускает `novus-agent`.

## 4. Проверка

```bash
sudo novus-agent version
sudo novus-agent pairing-status
```

Проверьте состояние узла в разделе **Infrastructure → Nodes** (`online`, актуальная метка времени телеметрии).

## 5. Откат

Если агент после обновления не выходит в сеть, подключитесь к узлу по SSH, восстановите `/usr/local/bin/novus-agent.bak` в `/usr/local/bin/novus-agent`, проверьте права `0755` и выполните `systemctl restart novus-agent`.
