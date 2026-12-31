---
id: panel-core-grpc-agent-contract
cluster: novus-os
category: panel-core-panel-core-api
order: 20
status: active
version: 0.12.1-dev
title: Panel-to-Agent gRPC Contract
description: Authoritative overview of the 5 gRPC services, TLS 1.3/mTLS + HMAC-SHA256
  signing, metadata headers, PTY relay, and NovusFileSystem status between panel-core
  and agent-core.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/grpc_agent_contract.md
managed_by: sync_private_docs
---
# Panel-to-Agent gRPC Contract

`agent-core/proto/` is the authoritative source for all protobuf definitions (`novus.proto`, `novus_fs.proto`, `novus_runtime_surface.proto`); `panel-core/core-go/proto/` mirrors the active subset (`agent_website_intent.proto`, `novus_runtime_vfs.proto`, `novus_ubuntu_pro.proto`, `os_lifecycle_readonly.proto`).

## Registered Services (`package novus.agent.v1`, `v0.8.1-dev`)

| Service | Proto RPCs | Implemented | Status |
| --- | ---: | ---: | --- |
| `NovusAgent` | 31 | 31 | Active (telemetry, OS lifecycle, snapshots, Ubuntu Pro, WAN cycles, Docker, `PtyStream`, pairing, `UpdateAgent`, `ExecuteWebsiteIntent`, DB artifacts) |
| `InstanceService` | 24 | 24 | Active (create/install/reinstall, preserving reinstall receipts, cross-node transfer, port check/allocate) |
| `BackupService` | 4 | 4 | Active (backup orchestration) |
| `NovusRuntimeSurface` | 78 | 78 | Active (inventory, Compose, VM CRUD/snapshots, federation placement/dispatch, VFS, ContainerFS, SSL metadata, containers/images) |
| `NovusFileSystem` | 6 | **1** | **Registered; `ReadFileStream` only** (remaining 5 RPCs return `Unimplemented`) |
| `grpc.health.v1.Health` | — | Yes | Unsigned readiness exception |

For the complete 143-RPC and 167-intent-method table, see `agent-core/docs/REFERENCE_RPC_AND_INTENTS.md`.

## Transport, Signing & Metadata

- **Transport:** TLS 1.3 mandatory (`MinVersion: tls.VersionTLS13`); production nodes enforce mTLS via `NOVUS_AGENT_GRPC_CLIENT_CA` (panel client certificate sealed with `/etc/novus/tls/panel-client.{crt,key}`).
- **Signing headers on every privileged RPC:** `x-panel-uuid`, `x-request-timestamp` (`±15s` default clock window), `x-signature` (lowercase hex HMAC-SHA256 over `payload || timestamp`).
- **Dynamic WS origin sync:** Authenticated gRPC calls may pass `x-novus-ws-allowed-origins` and `x-novus-panel-url` to refresh the agent's WebSocket allowlist without restart.
- **Database artifact intents:** `database.artifact.read` and `database.artifact.restore_copy` require a verified mTLS client peer certificate.
- **`matrix.deploy`:** Permitted on signed gRPC `ExecuteWebsiteIntent`; denied on unsigned Unix IPC.

## Browser PTY Terminal Path

Browser terminal sessions do **not** use `/ws/console`:

1. Client calls `POST /api/instances/{nid}/pty-ticket` on `novus-panel`.
2. `novus-panel` returns a single-use ticket signed with `NOVUS_PTY_TICKET_SECRET`.
3. Client opens WebSocket **`GET /ws/instances/{nid}/pty?ticket=...`** (`coder/websocket`).
4. `novus-panel` authorizes the session and relays frames to `novus-agent` (`NovusAgent.PtyStream` or `/api/servers/{id}/ws`).
