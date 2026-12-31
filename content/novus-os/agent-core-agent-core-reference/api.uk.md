---
id: agent-core-api
cluster: novus-os
category: agent-core-agent-core-reference
order: 45
status: active
version: 0.8.1-dev
title: "Контракт API та транспорту Agent-Core"
description: "Точний контракт транспортної автентифікації, підпису HMAC-SHA256, метаданих gRPC, HTTP-проб, консолі WebSocket, завантаження VFS через HTTPS, Unix IPC, SFTP та panel_command_worker."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/API.md
managed_by: sync_private_docs
---
# Контракт API та транспорту Agent-Core

Повний перелік усіх **5 сервісів gRPC (143 RPC)** і всіх **167 унікальних підписаних методів `ExecuteWebsiteIntent`** наведено в документі [Довідник gRPC RPC і підписаних інтентів](REFERENCE_RPC_AND_INTENTS.md).

## 1. Контракт автентифікації та підпису gRPC (`internal/security`)

Кожен привілейований виклик gRPC (унарний або потоковий) повинен містити три заголовки метаданих:

| Заголовок | Опис |
| --- | --- |
| `x-panel-uuid` | UUIDv7, що відповідає прив'язаному `panel_uuid`, зафіксованому в `/etc/novus/agent.yaml` |
| `x-request-timestamp` | Мітка часу Unix у секундах (типове допустиме відхилення: `±15s` через `NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS`) |
| `x-signature` | Шістнадцятковий рядок **HMAC-SHA256** у нижньому регістрі, обчислений за спільним майстер-секретом прив'язки |

**Вхідні дані підпису:**

- **Унарні запити:** необроблене серіалізоване корисне навантаження protobuf-запиту, після якого йде ASCII-рядок мітки часу (`payload || timestamp`). Для `CreateInstanceRequest` та `CreateInstalledInstanceRequest` застосовується детермінована серіалізація protobuf, щоб запобігти розходженню порядку полів.
- **Потокові запити:** перевіряються за першим кадром/повідомленням із використанням того самого контракту HMAC.
- **Винятки без підпису:** `NovusAgent.PairNode` та `grpc.health.v1.Health` (коли налаштовано `NOVUS_AGENT_GRPC_CLIENT_CA`, клієнтські сертифікати mTLS усе одно обов'язкові).

**Конвеєр перевірки (порядок виконання):**

1. TLS 1.3 (і перевірка клієнтського CA, коли ввімкнено mTLS)
2. Перевірка фіксації `x-panel-uuid` відносно `agent.yaml`
3. Перевірка відхилення мітки часу (`±15s`)
4. Розміщений у пам'яті `ReplayGuard` (відхиляє повторно надіслані підписи в межах часового вікна)
5. Обмежувач частоти `RateLimiter` за алгоритмом token-bucket (`600/min`, сплеск `120` типово)
6. Перевірка ліцензії Ed25519 (лише коли `NOVUS_LICENSE_ENFORCEMENT` не встановлено в `off` / не порожнє)
7. Запис подій аудиту у форматі JSON-lines (у stderr, якщо `NOVUS_AGENT_AUDIT_LOG_ENABLED=true`)

### Метадані динамічної синхронізації Origin для WebSocket

Автентифіковані виклики gRPC можуть передавати необов'язкові заголовки метаданих для оновлення списку дозволених Origin для WebSocket у пам'яті без перезапуску `novus-agent`:

- `x-novus-ws-allowed-origins` — список дозволених origin браузера через кому (наприклад, `https://panel.domain.com`)
- `x-novus-panel-url` — базовий URL панелі для обчислення origin і резервних локальних loopback origin

## 2. Статус `NovusFileSystem` та `matrix.deploy`

- **`NovusFileSystem` (`proto/novus_fs.proto`):** зареєстрований у `internal/grpcserver/daemon_runtime.go` та відображається як `SERVING` у gRPC health, **але реалізовано лише `ReadFileStream`**. Методи `ListDirectory`, `GetFileInfo`, `DeleteFile`, `SetPermissions` і `WriteFileStream` повертають `Unimplemented`. Для активних файлових операцій використовуйте RPC `NovusRuntimeSurface.Vfs*`.
- **`matrix.deploy`:** дозволений через **підписаний gRPC-виклик `ExecuteWebsiteIntent`** (`ipc_policy.go`), заборонений через непідписаний Unix IPC.
- **`database.artifact.read` і `database.artifact.restore_copy`:** окрім автентифікації HMAC вимагають підтвердженого клієнтського TLS-піра mTLS.

## 3. Слухач сумісності HTTP / WebSocket (`127.0.0.1:8080`)

| Ендпоінт | Метод | Автентифікація | Поведінка |
| --- | --- | --- | --- |
| `/api/v1/health` | `GET` | Немає (loopback) | Повертає `{"ok":true,"status":"...","unix_socket":"...","timestamp":"..."}` |
| `/api/servers/{id}/ws` | `GET` (WS) | Список дозволених Origin + контекстно-прив'язаний JWT | Потік консолі контейнера. Псевдоніми параметрів запиту: `node_uuid` / `node_id`, `session_uuid` / `session_id`. Записує журнал сесії до `/var/log/novus/containers/{id}/{timestamp}.log`. |
| `/api/v1/runtime/probes/{kind}` | `POST` | HMAC (`body + timestamp`), `x-panel-uuid`, Replay Guard | Типи: `http`, `tcp`, `ping`, `dns`, `a2s`. Ліміт тіла 64 КіБ; таймаут обмежується діапазоном `500..30000` мс. |
| `/ipc`, `/api/v1/ipc`, `/api/v1/web/ipc`, `/api/v1/web/ssl/certificates`, `/api/v1/web/ssl/certificates/`, `/api/v1/vfs/cloud/stream` | Будь-який | — | Повертає **`410 Gone`** (`legacy_ipc_removed`) |

### Тіло запиту runtime-проби (`POST /api/v1/runtime/probes/{kind}`)

```json
{
  "target": "https://panel.domain.com",
  "kind": "http",
  "expect_status": "2xx",
  "timeout_ms": 5000,
  "options": {
    "http_method": "GET",
    "http_verify_tls": true
  }
}
```

Підтримувані параметри `options`:
- `http`: `http_method`, `http_headers`, `http_body`, `http_follow_redirects`, `http_verify_tls`, `http_body_contains`, `http_body_regex`
- `tcp`: `tcp_tls`, `tcp_expect_banner`, `tcp_read_bytes`
- `ping`: `ping_count`
- `dns`: `dns_expect_type`, `dns_expect_value`
- `a2s`: `a2s_payload` (`info`, `player`, `rules`)

Відповідь:

```json
{
  "ok": true,
  "latency_ms": 14,
  "status_code": 200
}
```

## 4. Виділений слухач завантаження VFS через HTTPS (опційний)

Коли налаштовано всі чотири змінні `NOVUS_AGENT_UPLOAD_*`, агент відкриває:

- `POST /api/v1/vfs/stream-upload` (лише TLS; обслуговує потокові тіла Fetch через HTTP/2 за наявності TLS-проксі з підтримкою HTTP/2)
- Вимагає підписаний одноразовий квиток завантаження та заголовок `Origin`, зазначений у `NOVUS_AGENT_UPLOAD_ALLOWED_ORIGINS`.
- Коректне завершення роботи очікує до 5 секунд перед примусовим закриттям активних завантажень.

## 5. Unix Socket IPC (`/run/novus/agent.sock`)

- Права доступу до каталогу `0750`, до сокета `0660 root:<NOVUS_AGENT_IPC_GROUP>` (відхиляє `www-data`; повертається до `0600`).
- Необроблений JSON-запит `IPCRequest` дозволяє **лише** `agent.ping`, `ping` та `status`. Усі методи оболонки, життєвого циклу ОС, матриць і прямого керування Nginx заборонені й належать виключно до підписаного gRPC.

## 6. Слухач сумісності SSH / SFTP (`:2022`)

- Використовує автоматично згенерований ключ хоста RSA-2048 (`0600`).
- `handleSession` приймає **лише підсистему SFTP** — запити інтерактивної оболонки та `exec` відхиляються.
- Авторизація вимагає ключа прив'язаного вузла, `NOVUS_AGENT_INGRESS_SIGNING_SECRET` (або резервного спільного секрету) та довіреного HTTPS-origin панелі без префікса шляху.
- Обслуговує підтверджені bind-монтування екземплярів у `/var/lib/novus/volumes/<NID>/container`, змонтовані в `/data` або `/home/container`.

## 7. Вихідний воркер `panel_command_worker`

Вмикається за наявності `NOVUS_AGENT_PANEL_URL` і (`NOVUS_AGENT_PANEL_TOKEN` або спільного секрету). Отримує та підтверджує команди:

- `scheduler.task.execute`
- `backup.dispatch` (оголошує підтримку `backup.dispatch.durable.v1`)
- `monitoring.probe.execute` (`http`, `tcp`, `ping`, `dns`, `a2s`; `docker` і невідомі типи повертають `unsupported_kind`)

## 8. Поширені коди помилок

| Код | Значення |
| --- | --- |
| `legacy_ipc_removed` | Запит звернувся до застарілого шляху HTTP IPC / старого потоку (`410 Gone`) |
| `unsupported_platform` | `UpdateAgent` викликано поза платформами `linux/amd64` або `linux/arm64` |
| `upload_https_listener_config_incomplete` | Надано лише частину з 4 змінних `NOVUS_AGENT_UPLOAD_*` |
| `upload_tls_key_permissions_insecure` | Закритий ключ TLS для завантаження дозволяє доступ групі/іншим користувачам (потрібно `0600`) |
| `grpc_client_ca_read_failed` / `grpc_client_ca_invalid` | Недійсний PEM-файл `NOVUS_AGENT_GRPC_CLIENT_CA` |
| `grpc_mtls_server_keypair_invalid` / `grpc_server_keypair_invalid` | Не вдалося завантажити пару сертифікат/ключ сервера |
| `tls_cert_or_key_missing` | Не задано `NOVUS_AGENT_TLS_CERT` або `NOVUS_AGENT_TLS_KEY` |
| `unsupported_kind` | Непідтримуваний тип проби моніторингу в `panel_command_worker` |
