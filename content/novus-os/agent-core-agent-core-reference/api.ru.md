---
id: agent-core-api
cluster: novus-os
category: agent-core-agent-core-reference
order: 45
status: active
version: 0.8.1-dev
title: "Контракт API и транспорта Agent-Core"
description: "Точный контракт транспортной аутентификации, подписи HMAC-SHA256, метаданных gRPC, HTTP-проб, консоли WebSocket, загрузки VFS по HTTPS, Unix IPC, SFTP и panel_command_worker."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/API.md
managed_by: sync_private_docs
---
# Контракт API и транспорта Agent-Core

Полный перечень всех **5 сервисов gRPC (143 RPC)** и всех **167 уникальных подписанных методов `ExecuteWebsiteIntent`** приведён в документе [Справочник gRPC RPC и подписанных интентов](REFERENCE_RPC_AND_INTENTS.md).

## 1. Контракт аутентификации и подписи gRPC (`internal/security`)

Каждый привилегированный вызов gRPC (унарный или потоковый) должен содержать три заголовка метаданных:

| Заголовок | Описание |
| --- | --- |
| `x-panel-uuid` | UUIDv7, совпадающий с привязанным `panel_uuid`, зафиксированным в `/etc/novus/agent.yaml` |
| `x-request-timestamp` | Метка времени Unix в секундах (допустимое расхождение по умолчанию: `±15s` через `NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS`) |
| `x-signature` | Строчная шестнадцатеричная строка **HMAC-SHA256**, вычисленная с использованием общего мастер-секрета привязки |

**Входные данные подписи:**

- **Унарные запросы:** необработанные сериализованные данные protobuf-запроса, за которыми следует ASCII-строка метки времени (`payload || timestamp`). Для `CreateInstanceRequest` и `CreateInstalledInstanceRequest` применяется детерминированная сериализация protobuf для предотвращения расхождения порядка полей.
- **Потоковые запросы:** проверяются по первому кадру/сообщению с использованием того же контракта HMAC.
- **Исключения без подписи:** `NovusAgent.PairNode` и `grpc.health.v1.Health` (при настроенной переменной `NOVUS_AGENT_GRPC_CLIENT_CA` по-прежнему требуют клиентские сертификаты mTLS).

**Конвейер проверки (порядок выполнения):**

1. TLS 1.3 (и проверка клиентского CA при включённом mTLS)
2. Проверка фиксации `x-panel-uuid` относительно `agent.yaml`
3. Проверка расхождения метки времени (`±15s`)
4. Встроенный в память `ReplayGuard` (отклоняет повторно отправленные подписи в пределах временного окна)
5. Ограничитель частоты `RateLimiter` по алгоритму token-bucket (`600/min`, всплеск `120` по умолчанию)
6. Проверка лицензии Ed25519 (только если `NOVUS_LICENSE_ENFORCEMENT` не задано в `off` / не пусто)
7. Запись событий аудита в формате JSON-lines (в stderr при `NOVUS_AGENT_AUDIT_LOG_ENABLED=true`)

### Метаданные динамической синхронизации Origin для WebSocket

Аутентифицированные вызовы gRPC могут передавать необязательные заголовки метаданных для обновления списка разрешённых WebSocket Origin в памяти без перезапуска `novus-agent`:

- `x-novus-ws-allowed-origins` — список разрешённых origin браузера через запятую (например, `https://panel.domain.com`)
- `x-novus-panel-url` — базовый URL панели, используемый для вычисления origin и резервных локальных loopback origin

## 2. Статус `NovusFileSystem` и `matrix.deploy`

- **`NovusFileSystem` (`proto/novus_fs.proto`):** зарегистрирован в `internal/grpcserver/daemon_runtime.go` и отображается как `SERVING` в gRPC health, **однако реализован только метод `ReadFileStream`**. Методы `ListDirectory`, `GetFileInfo`, `DeleteFile`, `SetPermissions` и `WriteFileStream` возвращают `Unimplemented`. Для активных файловых операций используйте RPC `NovusRuntimeSurface.Vfs*`.
- **`matrix.deploy`:** разрешён через **подписанный gRPC-вызов `ExecuteWebsiteIntent`** (`ipc_policy.go`), запрещён через неподписанный Unix IPC.
- **`database.artifact.read` и `database.artifact.restore_copy`:** в дополнение к аутентификации HMAC требуют подтверждённый клиентский TLS-пир mTLS.

## 3. Прослушиватель совместимости HTTP / WebSocket (`127.0.0.1:8080`)

| Эндпоинт | Метод | Аутентификация | Поведение |
| --- | --- | --- | --- |
| `/api/v1/health` | `GET` | Нет (loopback) | Возвращает `{"ok":true,"status":"...","unix_socket":"...","timestamp":"..."}` |
| `/api/servers/{id}/ws` | `GET` (WS) | Список разрешённых Origin + контекстно-привязанный JWT | Поток консоли контейнера. Псевдонимы параметров запроса: `node_uuid` / `node_id`, `session_uuid` / `session_id`. Записывает журнал сессии в `/var/log/novus/containers/{id}/{timestamp}.log`. |
| `/api/v1/runtime/probes/{kind}` | `POST` | HMAC (`body + timestamp`), `x-panel-uuid`, Replay Guard | Типы: `http`, `tcp`, `ping`, `dns`, `a2s`. Ограничение тела 64 КиБ; таймаут ограничивается диапазоном `500..30000` мс. |
| `/ipc`, `/api/v1/ipc`, `/api/v1/web/ipc`, `/api/v1/web/ssl/certificates`, `/api/v1/web/ssl/certificates/`, `/api/v1/vfs/cloud/stream` | Любой | — | Возвращает **`410 Gone`** (`legacy_ipc_removed`) |

### Тело запроса runtime-пробы (`POST /api/v1/runtime/probes/{kind}`)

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

Поддерживаемые параметры `options`:
- `http`: `http_method`, `http_headers`, `http_body`, `http_follow_redirects`, `http_verify_tls`, `http_body_contains`, `http_body_regex`
- `tcp`: `tcp_tls`, `tcp_expect_banner`, `tcp_read_bytes`
- `ping`: `ping_count`
- `dns`: `dns_expect_type`, `dns_expect_value`
- `a2s`: `a2s_payload` (`info`, `player`, `rules`)

Ответ:

```json
{
  "ok": true,
  "latency_ms": 14,
  "status_code": 200
}
```

## 4. Выделенный прослушиватель загрузки VFS по HTTPS (опциональный)

Когда настроены все четыре переменные `NOVUS_AGENT_UPLOAD_*`, агент открывает:

- `POST /api/v1/vfs/stream-upload` (только TLS; обслуживает потоковые тела Fetch по HTTP/2 при наличии TLS-прокси с поддержкой HTTP/2)
- Требует подписанный одноразовый билет загрузки и заголовок `Origin`, присутствующий в `NOVUS_AGENT_UPLOAD_ALLOWED_ORIGINS`.
- Корректное завершение работы ожидает до 5 секунд перед принудительным закрытием активных загрузок.

## 5. Unix Socket IPC (`/run/novus/agent.sock`)

- Права доступа к каталогу `0750`, к сокету `0660 root:<NOVUS_AGENT_IPC_GROUP>` (отклоняет `www-data`; выполняет откат к `0600`).
- Необработанный JSON-запрос `IPCRequest` разрешает **только** `agent.ping`, `ping` и `status`. Все методы оболочки, жизненного цикла ОС, матриц и прямого управления Nginx запрещены и доступны исключительно через подписанный gRPC.

## 6. Прослушиватель совместимости SSH / SFTP (`:2022`)

- Использует автоматически сгенерированный ключ хоста RSA-2048 (`0600`).
- `handleSession` принимает **только подсистему SFTP** — запросы интерактивной оболочки и `exec` отклоняются.
- Авторизация требует ключ привязанного узла, `NOVUS_AGENT_INGRESS_SIGNING_SECRET` (или резервный общий секрет) и доверенный HTTPS-origin панели без префикса пути.
- Обслуживает подтверждённые bind-монтирования экземпляров в `/var/lib/novus/volumes/<NID>/container`, смонтированные в `/data` или `/home/container`.

## 7. Исходящий воркер `panel_command_worker`

Включается при заданных `NOVUS_AGENT_PANEL_URL` и (`NOVUS_AGENT_PANEL_TOKEN` либо общем секрете). Запрашивает и подтверждает следующие команды:

- `scheduler.task.execute`
- `backup.dispatch` (объявляет поддержку `backup.dispatch.durable.v1`)
- `monitoring.probe.execute` (`http`, `tcp`, `ping`, `dns`, `a2s`; тип `docker` и неизвестные типы возвращают `unsupported_kind`)

## 8. Распространённые коды ошибок

| Код | Значение |
| --- | --- |
| `legacy_ipc_removed` | Запрос обратился к устаревшему пути HTTP IPC / старого потока (`410 Gone`) |
| `unsupported_platform` | `UpdateAgent` вызван вне платформ `linux/amd64` или `linux/arm64` |
| `upload_https_listener_config_incomplete` | Передано только подмножество из 4 переменных `NOVUS_AGENT_UPLOAD_*` |
| `upload_tls_key_permissions_insecure` | Закрытый ключ TLS для загрузки допускает доступ группы/остальных пользователей (требуется `0600`) |
| `grpc_client_ca_read_failed` / `grpc_client_ca_invalid` | Недействительный PEM-файл `NOVUS_AGENT_GRPC_CLIENT_CA` |
| `grpc_mtls_server_keypair_invalid` / `grpc_server_keypair_invalid` | Не удалось загрузить пару сертификат/ключ сервера |
| `tls_cert_or_key_missing` | Переменная `NOVUS_AGENT_TLS_CERT` или `NOVUS_AGENT_TLS_KEY` не задана |
| `unsupported_kind` | Неподдерживаемый тип пробы мониторинга в `panel_command_worker` |
