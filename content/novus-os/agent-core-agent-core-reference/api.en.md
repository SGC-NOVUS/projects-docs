---
id: agent-core-api
cluster: novus-os
category: agent-core-agent-core-reference
order: 45
status: active
version: 0.8.1-dev
title: Agent-Core API & Transport Contract
description: Exact transport authentication, HMAC-SHA256 signing, gRPC metadata, HTTP
  probes, WebSocket console, HTTPS VFS upload, Unix IPC, SFTP, and panel_command_worker
  contracts.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/API.md
managed_by: sync_private_docs
---
# Agent-Core API & Transport Contract

For the complete list of all **5 gRPC services (143 RPCs)** and all **167 distinct signed `ExecuteWebsiteIntent` methods**, see [gRPC RPC & Signed Intent Reference](REFERENCE_RPC_AND_INTENTS.md).

## 1. gRPC Authentication & Signing Contract (`internal/security`)

Every privileged gRPC call (unary or stream) must include three metadata headers:

| Header | Description |
| --- | --- |
| `x-panel-uuid` | UUIDv7 matching the paired `panel_uuid` locked in `/etc/novus/agent.yaml` |
| `x-request-timestamp` | Unix timestamp in seconds (accepted skew default: `±15s` via `NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS`) |
| `x-signature` | Lowercase hex **HMAC-SHA256** using the paired master secret |

**Signature input:**

- **Unary requests:** raw serialized protobuf request payload followed by the ASCII timestamp string (`payload || timestamp`). `CreateInstanceRequest` and `CreateInstalledInstanceRequest` use deterministic protobuf marshaling to prevent field-order drift.
- **Streaming requests:** verified on the first frame/message using the same HMAC contract.
- **Unsigned exceptions:** `NovusAgent.PairNode` and `grpc.health.v1.Health` (still require mTLS client certificates when `NOVUS_AGENT_GRPC_CLIENT_CA` is configured).

**Enforcement pipeline (order):**

1. TLS 1.3 (and client CA verification when mTLS is enabled)
2. `x-panel-uuid` lock check against `agent.yaml`
3. Timestamp skew check (`±15s`)
4. In-memory `ReplayGuard` (rejects replayed signatures within the clock window)
5. Token-bucket `RateLimiter` (`600/min`, burst `120` default)
6. Ed25519 license check (only when `NOVUS_LICENSE_ENFORCEMENT` is not `off` / unset)
7. JSON-lines audit event emission (stderr, when `NOVUS_AGENT_AUDIT_LOG_ENABLED=true`)

### Dynamic WebSocket Origin Sync Metadata

Authenticated gRPC calls may carry optional metadata headers to refresh the in-memory WebSocket allowlist without restarting `novus-agent`:

- `x-novus-ws-allowed-origins` — comma-separated list of allowed browser origins (e.g., `https://panel.domain.com`)
- `x-novus-panel-url` — Panel base URL used to derive the origin plus local loopback fallback origins

## 2. `NovusFileSystem` & `matrix.deploy` Status

- **`NovusFileSystem` (`proto/novus_fs.proto`):** registered in `internal/grpcserver/daemon_runtime.go` and advertised as `SERVING` in gRPC health, **but only `ReadFileStream` is implemented**. `ListDirectory`, `GetFileInfo`, `DeleteFile`, `SetPermissions`, and `WriteFileStream` return `Unimplemented`. Use `NovusRuntimeSurface.Vfs*` RPCs for active file operations.
- **`matrix.deploy`:** allowed on **signed gRPC `ExecuteWebsiteIntent`** (`ipc_policy.go`), denied on unsigned Unix IPC.
- **`database.artifact.read` and `database.artifact.restore_copy`:** require a verified mTLS client TLS peer in addition to HMAC authentication.

## 3. Compatibility HTTP / WebSocket Listener (`127.0.0.1:8080`)

| Endpoint | Method | Auth | Behavior |
| --- | --- | --- | --- |
| `/api/v1/health` | `GET` | None (loopback) | Returns `{"ok":true,"status":"...","unix_socket":"...","timestamp":"..."}` |
| `/api/servers/{id}/ws` | `GET` (WS) | Origin allowlist + context-bound JWT | Container console stream. Query aliases: `node_uuid` / `node_id`, `session_uuid` / `session_id`. Writes session log under `/var/log/novus/containers/{id}/{timestamp}.log`. |
| `/api/v1/runtime/probes/{kind}` | `POST` | HMAC (`body + timestamp`), `x-panel-uuid`, replay guard | Kinds: `http`, `tcp`, `ping`, `dns`, `a2s`. 64 KiB body cap; timeout clamped to `500..30000` ms. |
| `/ipc`, `/api/v1/ipc`, `/api/v1/web/ipc`, `/api/v1/web/ssl/certificates`, `/api/v1/web/ssl/certificates/`, `/api/v1/vfs/cloud/stream` | Any | — | Returns **`410 Gone`** (`legacy_ipc_removed`) |

### Runtime Probe Payload (`POST /api/v1/runtime/probes/{kind}`)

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

Supported `options`:
- `http`: `http_method`, `http_headers`, `http_body`, `http_follow_redirects`, `http_verify_tls`, `http_body_contains`, `http_body_regex`
- `tcp`: `tcp_tls`, `tcp_expect_banner`, `tcp_read_bytes`
- `ping`: `ping_count`
- `dns`: `dns_expect_type`, `dns_expect_value`
- `a2s`: `a2s_payload` (`info`, `player`, `rules`)

Response:

```json
{
  "ok": true,
  "latency_ms": 14,
  "status_code": 200
}
```

## 4. Dedicated HTTPS VFS Upload Listener (Opt-In)

When all four `NOVUS_AGENT_UPLOAD_*` variables are configured, the agent exposes:

- `POST /api/v1/vfs/stream-upload` (TLS only; serves streaming Fetch bodies over HTTP/2 when fronted by HTTP/2-capable TLS)
- Requires a signed single-use upload ticket and an `Origin` listed in `NOVUS_AGENT_UPLOAD_ALLOWED_ORIGINS`.
- Graceful shutdown waits up to 5 seconds before force-closing active uploads.

## 5. Unix Socket IPC (`/run/novus/agent.sock`)

- Directory mode `0750`, socket mode `0660 root:<NOVUS_AGENT_IPC_GROUP>` (rejects `www-data`; falls back to `0600`).
- Raw JSON `IPCRequest` allows **only** `agent.ping`, `ping`, and `status`. All shell, OS lifecycle, matrix, and raw Nginx methods are denied and belong exclusively on signed gRPC.

## 6. SSH / SFTP Compatibility Listener (`:2022`)

- Uses an auto-generated RSA-2048 host key (`0600`).
- `handleSession` accepts the **SFTP subsystem only** — interactive shell and `exec` requests are rejected.
- Authorization requires the paired node key, `NOVUS_AGENT_INGRESS_SIGNING_SECRET` (or shared secret fallback), and a trusted HTTPS Panel origin without path prefix.
- Serves confirmed instance bind mounts under `/var/lib/novus/volumes/<NID>/container` mounted at `/data` or `/home/container`.

## 7. Outbound `panel_command_worker`

Enabled when `NOVUS_AGENT_PANEL_URL` plus (`NOVUS_AGENT_PANEL_TOKEN` or shared secret) are set. Pulls and acknowledges:

- `scheduler.task.execute`
- `backup.dispatch` (advertises `backup.dispatch.durable.v1`)
- `monitoring.probe.execute` (`http`, `tcp`, `ping`, `dns`, `a2s`; `docker` and unknown kinds return `unsupported_kind`)

## 8. Common Error Codes

| Code | Meaning |
| --- | --- |
| `legacy_ipc_removed` | Request hit a deprecated HTTP IPC / legacy stream path (`410 Gone`) |
| `unsupported_platform` | `UpdateAgent` invoked outside `linux/amd64` or `linux/arm64` |
| `upload_https_listener_config_incomplete` | Only a subset of the 4 `NOVUS_AGENT_UPLOAD_*` variables were provided |
| `upload_tls_key_permissions_insecure` | Upload TLS private key allows group/world access (requires `0600`) |
| `grpc_client_ca_read_failed` / `grpc_client_ca_invalid` | Invalid `NOVUS_AGENT_GRPC_CLIENT_CA` PEM file |
| `grpc_mtls_server_keypair_invalid` / `grpc_server_keypair_invalid` | Server certificate/key pair failed to load |
| `tls_cert_or_key_missing` | `NOVUS_AGENT_TLS_CERT` or `NOVUS_AGENT_TLS_KEY` unset |
| `unsupported_kind` | Unsupported monitoring probe kind in `panel_command_worker` |
