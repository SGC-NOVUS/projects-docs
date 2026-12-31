---
id: panel-core-grpc-agent-contract
cluster: novus-os
category: panel-core-panel-core-api
order: 20
status: active
version: 0.12.1-dev
title: "gRPC-контракт між панеллю й агентом"
description: "Авторитетний огляд 5 gRPC-сервісів, TLS 1.3/mTLS і підпису HMAC-SHA256, заголовків метаданих, ретрансляції PTY та статусу NovusFileSystem між panel-core і agent-core."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/grpc_agent_contract.md
managed_by: sync_private_docs
---
# gRPC-контракт між панеллю й агентом

`agent-core/proto/` є авторитетним джерелом усіх визначень protobuf (`novus.proto`, `novus_fs.proto`, `novus_runtime_surface.proto`); `panel-core/core-go/proto/` дзеркалює активну підмножину (`agent_website_intent.proto`, `novus_runtime_vfs.proto`, `novus_ubuntu_pro.proto`, `os_lifecycle_readonly.proto`).

## Зареєстровані сервіси (`package novus.agent.v1`, `v0.8.1-dev`)

| Сервіс | Proto RPC | Реалізовано | Статус |
| --- | ---: | ---: | --- |
| `NovusAgent` | 31 | 31 | Активний (телеметрія, життєвий цикл ОС, знімки, Ubuntu Pro, цикли WAN, Docker, `PtyStream`, прив'язка, `UpdateAgent`, `ExecuteWebsiteIntent`, артефакти БД) |
| `InstanceService` | 24 | 24 | Активний (створення/встановлення/перевстановлення, квитанції Preserving Reinstall, перенесення між вузлами, перевірка/виділення портів) |
| `BackupService` | 4 | 4 | Активний (оркестрація резервного копіювання) |
| `NovusRuntimeSurface` | 78 | 78 | Активний (інвентаризація, Compose, CRUD/знімки ВМ, федеративне розміщення/диспетчеризація, VFS, ContainerFS, метадані SSL, контейнери/образи) |
| `NovusFileSystem` | 6 | **1** | **Зареєстрований; лише `ReadFileStream`** (решта 5 RPC повертають `Unimplemented`) |
| `grpc.health.v1.Health` | — | Так | Виняток готовності без підпису |

Повну таблицю зі 143 RPC і 167 методів інтентів див. у `agent-core/docs/REFERENCE_RPC_AND_INTENTS.md`.

## Транспорт, підпис і метадані

- **Транспорт:** TLS 1.3 обов'язковий (`MinVersion: tls.VersionTLS13`); робочі вузли примусово вимагають mTLS через `NOVUS_AGENT_GRPC_CLIENT_CA` (клієнтський сертифікат панелі запечатано з `/etc/novus/tls/panel-client.{crt,key}`).
- **Заголовки підпису для кожного привілейованого RPC:** `x-panel-uuid`, `x-request-timestamp` (типове вікно розбіжності часу `±15s`), `x-signature` (HMAC-SHA256 у нижньому регістрі hex від `payload || timestamp`).
- **Динамічна синхронізація origin WebSocket:** автентифіковані виклики gRPC можуть передавати `x-novus-ws-allowed-origins` і `x-novus-panel-url` для оновлення білого списку WebSocket агента без перезапуску.
- **Інтенти артефактів баз даних:** `database.artifact.read` і `database.artifact.restore_copy` вимагають перевіреного клієнтського сертифіката mTLS.
- **`matrix.deploy`:** дозволено через підписаний gRPC `ExecuteWebsiteIntent`; заборонено через непідписаний Unix IPC.

## Шлях браузерного терміналу PTY

Сесії браузерного терміналу **не** використовують `/ws/console`:

1. Клієнт викликає `POST /api/instances/{nid}/pty-ticket` у `novus-panel`.
2. `novus-panel` повертає одноразовий тикет, підписаний `NOVUS_PTY_TICKET_SECRET`.
3. Клієнт відкриває WebSocket **`GET /ws/instances/{nid}/pty?ticket=...`** (`coder/websocket`).
4. `novus-panel` авторизує сесію та ретранслює кадри до `novus-agent` (`NovusAgent.PtyStream` або `/api/servers/{id}/ws`).
