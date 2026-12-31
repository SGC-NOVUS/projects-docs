---
id: agent-core-pairing
cluster: novus-os
category: agent-core-agent-core-operations
order: 70
status: active
version: 0.8.1-dev
title: "Спарювання вузлів і керування станом"
description: "Повний посібник зі спарювання novus-agent із novus-panel за допомогою одноразових токенів UUIDv7, перегляду статусу лише для читання, зашифрованого стану agent.yaml, ротації секретів і відвʼязки."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/PAIRING.md
managed_by: sync_private_docs
translation_status: translated
---
# Спарювання вузлів і керування станом

Спарювання привʼязує екземпляр `novus-agent` (`agent_uuid`, RFC 9562 UUIDv7) до єдиного рівня керування `novus-panel` (`panel_uuid`, UUIDv7) і встановлює спільний майстер-секрет, що використовується для автентифікації HMAC-SHA256.

## Зашифрований файл стану (`agent.yaml`)

`internal/agentstate` зберігає стан спарювання за шляхом `NOVUS_AGENT_STATE_FILE` (за замовчуванням `/etc/novus/agent.yaml`, `0600`) усередині **зашифрованого конверта YAML AES-256-GCM**, який використовує ключ `NOVUS_AGENT_STATE_ENCRYPTION_KEY`.

Збережуваний стан включає:

- `agent_uuid` (UUIDv7)
- `panel_uuid` (порожнє значення до виконання спарювання)
- Майстер-секрет (для перевірки HMAC-SHA256)
- Одноразові токени спарювання, хешовані за допомогою SHA-256, із мітками часу завершення терміну дії

> **Попередження:** Якщо ключ `NOVUS_AGENT_STATE_ENCRYPTION_KEY` втрачено або змінено без розшифрування та міграції `agent.yaml`, агент не зможе завантажити наявний стан спарювання. Завжди зберігайте ключ у менеджері секретів або в резервній копії поза хостом.

## Генерація токена спарювання

```bash
sudo novus-agent generate-pairing-token --ttl-minutes 15
```

- **Прапорець:** `--ttl-minutes` (за замовчуванням береться з `NOVUS_AGENT_PAIRING_TOKEN_TTL_MINUTES`, резервне значення — `15`; значення `< 1` скидаються на `15`).
- **Stdout:** необроблений одноразовий токен у форматі `npair_<uuidv7>_<base64>`.
- **Stderr:** зведення метаданих (`agent_uuid`, `expires_at`, `ttl`).
- В `agent.yaml` записується лише **хеш SHA-256** токена. Після використання викликом `PairNode` токен негайно анулюється.

## Перевірка статусу спарювання (лише для читання)

```bash
sudo novus-agent pairing-status
```

Виводить JSON без зміни стану та без друку жодних секретів чи токенів:

```json
{
  "agent_uuid": "019...",
  "panel_uuid": "019...",
  "paired": true
}
```

## Процес спарювання (`NovusAgent.PairNode`)

1. Оператор генерує токен на вузлі та надсилає його разом з адресою `node1.domain.com:9443` у `novus-panel`.
2. `PairNode` — один із двох навмисно непідписаних винятків gRPC (клієнтський сертифікат mTLS усе одно потрібен, коли задано змінну `NOVUS_AGENT_GRPC_CLIENT_CA`).
3. Агент перевіряє хеш токена, термін дії та UUIDv7 `panel_uuid`, зберігає привʼязку до панелі та майстер-секрет у зашифрований `agent.yaml` і повертає привʼязаний `agent_uuid`.
4. Усі подальші привілейовані RPC перевіряють, що заголовок `x-panel-uuid` збігається із зафіксованим `panel_uuid`.

## Ротація секрету та відвʼязка вузла

- **`NovusAgent.RotateMasterSecret`:** підписаний RPC, який дає змогу `novus-panel` виконувати ротацію майстер-секрету HMAC на місці без скасування спарювання.
- **`NovusAgent.UnclaimNode`:** підписаний RPC, що очищує привʼязку `panel_uuid`, аби вузол можна було спарити з іншим екземпляром панелі.
- **Локальне попереднє спарювання:** під час початкового завантаження на хості панелі через `novus-installer` крок 14 записує `agent.yaml` безпосередньо та фіксує відповідний рядок у таблиці `panel_nodes` (ручний токен не потрібен).
