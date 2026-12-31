---
id: agent-core-pairing
cluster: novus-os
category: agent-core-agent-core-operations
order: 70
status: active
version: 0.8.1-dev
title: "Сопряжение узлов и управление состоянием"
description: "Полное руководство по сопряжению novus-agent с novus-panel с помощью одноразовых токенов UUIDv7, просмотру статуса только для чтения, зашифрованному состоянию agent.yaml, ротации секретов и отвязке."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/PAIRING.md
managed_by: sync_private_docs
translation_status: translated
---
# Сопряжение узлов и управление состоянием

Сопряжение привязывает экземпляр `novus-agent` (`agent_uuid`, RFC 9562 UUIDv7) к единственному уровню управления `novus-panel` (`panel_uuid`, UUIDv7) и устанавливает общий мастер-секрет, используемый для аутентификации HMAC-SHA256.

## Зашифрованный файл состояния (`agent.yaml`)

`internal/agentstate` сохраняет состояние сопряжения по пути `NOVUS_AGENT_STATE_FILE` (по умолчанию `/etc/novus/agent.yaml`, `0600`) внутри **зашифрованного конверта YAML AES-256-GCM**, использующего ключ `NOVUS_AGENT_STATE_ENCRYPTION_KEY`.

Сохраняемое состояние включает:

- `agent_uuid` (UUIDv7)
- `panel_uuid` (пустое значение до выполнения сопряжения)
- Мастер-секрет (для проверки HMAC-SHA256)
- Одноразовые токены сопряжения, хешированные с помощью SHA-256, с метками времени истечения срока действия

> **Предупреждение:** Если ключ `NOVUS_AGENT_STATE_ENCRYPTION_KEY` утерян или изменён без расшифровки и миграции `agent.yaml`, агент не сможет загрузить существующее состояние сопряжения. Всегда храните ключ в менеджере секретов или в резервной копии вне хоста.

## Генерация токена сопряжения

```bash
sudo novus-agent generate-pairing-token --ttl-minutes 15
```

- **Флаг:** `--ttl-minutes` (по умолчанию берётся из `NOVUS_AGENT_PAIRING_TOKEN_TTL_MINUTES`, резервное значение — `15`; значения `< 1` сбрасываются на `15`).
- **Stdout:** необработанный одноразовый токен в формате `npair_<uuidv7>_<base64>`.
- **Stderr:** сводка метаданных (`agent_uuid`, `expires_at`, `ttl`).
- В `agent.yaml` записывается только **хеш SHA-256** токена. После использования вызовом `PairNode` токен немедленно аннулируется.

## Проверка статуса сопряжения (только для чтения)

```bash
sudo novus-agent pairing-status
```

Выводит JSON без изменения состояния и без печати каких-либо секретов или токенов:

```json
{
  "agent_uuid": "019...",
  "panel_uuid": "019...",
  "paired": true
}
```

## Процесс сопряжения (`NovusAgent.PairNode`)

1. Оператор генерирует токен на узле и отправляет его вместе с адресом `node1.domain.com:9443` в `novus-panel`.
2. `PairNode` — одно из двух намеренно неподписанных исключений gRPC (клиентский сертификат mTLS по-прежнему требуется, когда задана переменная `NOVUS_AGENT_GRPC_CLIENT_CA`).
3. Агент проверяет хеш токена, срок действия и UUIDv7 `panel_uuid`, сохраняет привязку к панели и мастер-секрет в зашифрованный `agent.yaml` и возвращает привязанный `agent_uuid`.
4. Все последующие привилегированные RPC проверяют, что заголовок `x-panel-uuid` совпадает с зафиксированным `panel_uuid`.

## Ротация секрета и отвязка узла

- **`NovusAgent.RotateMasterSecret`:** подписанный RPC, позволяющий `novus-panel` выполнять ротацию мастер-секрета HMAC на месте без отмены сопряжения.
- **`NovusAgent.UnclaimNode`:** подписанный RPC, очищающий привязку `panel_uuid`, чтобы узел можно было сопрячь с другим экземпляром панели.
- **Локальное предварительное сопряжение:** при начальной загрузке на хосте панели через `novus-installer` шаг 14 записывает `agent.yaml` напрямую и фиксирует соответствующую строку в таблице `panel_nodes` (ручной токен не требуется).
