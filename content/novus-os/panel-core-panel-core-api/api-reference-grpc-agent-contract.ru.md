---
id: panel-core-grpc-agent-contract
cluster: novus-os
category: panel-core-panel-core-api
order: 20
status: active
version: 0.12.1-dev
title: "gRPC-контракт между панелью и агентом"
description: "Авторитетный обзор 5 gRPC-сервисов, TLS 1.3/mTLS и подписи HMAC-SHA256, заголовков метаданных, ретрансляции PTY и статуса NovusFileSystem между panel-core и agent-core."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/grpc_agent_contract.md
managed_by: sync_private_docs
---
# gRPC-контракт между панелью и агентом

`agent-core/proto/` является авторитетным источником всех определений protobuf (`novus.proto`, `novus_fs.proto`, `novus_runtime_surface.proto`); `panel-core/core-go/proto/` зеркалирует активное подмножество (`agent_website_intent.proto`, `novus_runtime_vfs.proto`, `novus_ubuntu_pro.proto`, `os_lifecycle_readonly.proto`).

## Зарегистрированные сервисы (`package novus.agent.v1`, `v0.8.1-dev`)

| Сервис | Proto RPC | Реализовано | Статус |
| --- | ---: | ---: | --- |
| `NovusAgent` | 31 | 31 | Активен (телеметрия, жизненный цикл ОС, снимки, Ubuntu Pro, циклы WAN, Docker, `PtyStream`, привязка, `UpdateAgent`, `ExecuteWebsiteIntent`, артефакты БД) |
| `InstanceService` | 24 | 24 | Активен (создание/установка/переустановка, квитанции Preserving Reinstall, перенос между узлами, проверка/выделение портов) |
| `BackupService` | 4 | 4 | Активен (оркестрация резервного копирования) |
| `NovusRuntimeSurface` | 78 | 78 | Активен (инвентаризация, Compose, CRUD/снимки ВМ, федеративное размещение/диспетчеризация, VFS, ContainerFS, метаданные SSL, контейнеры/образы) |
| `NovusFileSystem` | 6 | **1** | **Зарегистрирован; только `ReadFileStream`** (остальные 5 RPC возвращают `Unimplemented`) |
| `grpc.health.v1.Health` | — | Да | Исключение готовности без подписи |

Полную таблицу из 143 RPC и 167 методов интентов см. в `agent-core/docs/REFERENCE_RPC_AND_INTENTS.md`.

## Транспорт, подпись и метаданные

- **Транспорт:** TLS 1.3 обязателен (`MinVersion: tls.VersionTLS13`); рабочие узлы принудительно требуют mTLS через `NOVUS_AGENT_GRPC_CLIENT_CA` (клиентский сертификат панели запечатан с `/etc/novus/tls/panel-client.{crt,key}`).
- **Заголовки подписи для каждого привилегированного RPC:** `x-panel-uuid`, `x-request-timestamp` (окно расхождения времени по умолчанию `±15s`), `x-signature` (HMAC-SHA256 в нижнем регистре hex от `payload || timestamp`).
- **Динамическая синхронизация origin WebSocket:** аутентифицированные вызовы gRPC могут передавать `x-novus-ws-allowed-origins` и `x-novus-panel-url` для обновления белого списка WebSocket агента без перезапуска.
- **Интенты артефактов баз данных:** `database.artifact.read` и `database.artifact.restore_copy` требуют проверенного клиентского сертификата mTLS.
- **`matrix.deploy`:** разрешён через подписанный gRPC `ExecuteWebsiteIntent`; запрещён через неподписанный Unix IPC.

## Путь браузерного терминала PTY

Сессии браузерного терминала **не** используют `/ws/console`:

1. Клиент вызывает `POST /api/instances/{nid}/pty-ticket` в `novus-panel`.
2. `novus-panel` возвращает одноразовый тикет, подписанный `NOVUS_PTY_TICKET_SECRET`.
3. Клиент открывает WebSocket **`GET /ws/instances/{nid}/pty?ticket=...`** (`coder/websocket`).
4. `novus-panel` авторизует сессию и ретранслирует кадры в `novus-agent` (`NovusAgent.PtyStream` или `/api/servers/{id}/ws`).
