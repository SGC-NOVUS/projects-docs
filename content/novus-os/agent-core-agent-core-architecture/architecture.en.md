---
id: agent-core-architecture
cluster: novus-os
category: agent-core-agent-core-architecture
order: 30
status: active
version: 0.8.1-dev
title: Agent-Core Architecture
description: Internal architecture of novus-agent v0.8.1-dev, including binaries,
  CLI commands, gRPC services, compatibility listeners, internal modules, packages,
  and systemd lifecycle.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/ARCHITECTURE.md
managed_by: sync_private_docs
---
# Agent-Core Architecture

`novus-agent` (`v0.8.1-dev`) is a Linux-only static Go binary acting as the privileged **data-plane** for NOVUS-OS. All runtime configuration is loaded exclusively from environment variables via `internal/config/config.go` (`LoadFromEnv()`) — there is no YAML/JSON daemon config file loader (`/etc/novus/agent.yaml` stores encrypted pairing state only).

## High-Level Component Diagram

```mermaid
flowchart TB
  Panel["novus-panel (Control-Plane)"] -->|"gRPC TLS 1.3 / mTLS + HMAC-SHA256 (:9443)"| GRPC["internal/grpcserver"]
  Panel -->|"WS Console (/api/servers/{id}/ws)"| HTTP["HTTP/WS Listener (127.0.0.1:8080)"]
  Panel -->|"Signed HTTP Probes (/api/v1/runtime/probes/{kind})"| HTTP
  Browser["Operator Browser (ticket)"] -->|"HTTPS Stream Upload (opt-in)"| Upload["Dedicated Upload HTTPS Listener"]
  Client["SFTP Client"] -->|"SSH/SFTP only (:2022)"| SSH["internal/sshserver"]
  Worker["panel_command_worker (outbound)"] -->|"Pull/ACK"| Panel

  GRPC --> Sec["internal/security (HMAC, Replay, RateLimit, Audit, License)"]
  Sec --> Mods["internal/modules/* (8 modules)"]
  Sec --> Pkgs["pkg/* (Docker, VFS, Nginx, ACME, CloudVFS, SiteBackup, Supervisor, Matrix)"]
  Local["Local tooling"] -->|"Unix IPC (/run/novus/agent.sock)"| IPC["agent.ping / ping / status only"]
```

## Binaries & CLI Commands

### 1. `novus-agent` (`main.go`, Cobra CLI)

Defaults to `daemon` when invoked with no subcommand.

| Command | Flags | Behavior |
| --- | --- | --- |
| `daemon` *(default)* | — | Starts gRPC server, scheduler, HTTP/WS/probe server, Unix IPC socket, SFTP server, `panel_command_worker`, optional HTTPS VFS upload listener, and `sd_notify` / watchdog loop |
| `generate-pairing-token` | `--ttl-minutes <int>` (default from `NOVUS_AGENT_PAIRING_TOKEN_TTL_MINUTES`, fallback `15`) | Emits one-time `npair_<uuidv7>_<b64>` token to stdout; prints `agent_uuid`, `expires_at`, and `ttl` to stderr |
| `pairing-status` | — | Read-only JSON: `{"agent_uuid","panel_uuid","paired"}` |
| `version` | — | Prints `novus-agent <buildinfo.Version>` |

### 2. `novus-grpc-probe` (`cmd/novus-grpc-probe/main.go`)

Standalone diagnostic CLI for verifying gRPC connectivity, mTLS, HMAC signing, telemetry, network usage, and WAN traffic deltas.

Flags: `-endpoint` (`NOVUS_AGENT_GRPC_ENDPOINT`, default `127.0.0.1:9443`), `-panel-uuid` (`NOVUS_PANEL_UUID`), `-master-secret` (`AGENT_SHARED_SECRET`), `-node-uuid` (`NOVUS_LOCAL_AGENT_ID`, default `local`), `-mode` (`telemetry|network-usage|wan-deltas|all`, default `telemetry`), `-timeout` (`8`s), `-insecure` (`true`), `-tls-ca`, `-tls-server-name`, `-tls-client-cert`, `-tls-client-key`, `-since`, `-cycle-start`, `-cycle-end`, `-iface`.

## Registered Transports

| Transport | Default Bind | Auth / Boundary |
| --- | --- | --- |
| **gRPC (`novus.agent.v1`)** | `:9443` | TLS 1.3 mandatory (`MinVersion: tls.VersionTLS13` on both mTLS and fallback paths). Client CA mTLS enforced when `NOVUS_AGENT_GRPC_CLIENT_CA` is set. HMAC-SHA256 + 15s clock window + replay guard + rate limit (`600/min`, burst `120`) on privileged RPCs. |
| **gRPC Health (`grpc.health.v1.Health`)** | `:9443` | Unsigned exception; reports `SERVING` for `""` plus registered service names and legacy aliases. |
| **HTTP / WebSocket** | `127.0.0.1:8080` | `GET /api/v1/health`, `/api/servers/{id}/ws` (Origin-checked, JWT context-bound), signed `POST /api/v1/runtime/probes/{kind}` (`http`, `tcp`, `ping`, `dns`, `a2s`, 64 KiB cap). Legacy `/ipc`, `/api/v1/ipc`, `/api/v1/web/ipc`, `/api/v1/web/ssl/certificates*`, `/api/v1/vfs/cloud/stream` return `410 Gone` (`legacy_ipc_removed`). |
| **Dedicated HTTPS VFS Upload** | disabled (opt-in) | Enabled only when all 4 `NOVUS_AGENT_UPLOAD_*` vars are configured. Serves `POST /api/v1/vfs/stream-upload` over TLS only; 5s graceful shutdown timeout. |
| **Unix Socket IPC** | `/run/novus/agent.sock` | Dir `0750`, socket `0660 root:<NOVUS_AGENT_IPC_GROUP>` (rejects `www-data`; falls back to `0600`). Raw JSON IPC allows only `agent.ping`, `ping`, `status`; everything else is denied. |
| **SSH / SFTP** | `:2022` | Auto-generates/enforces `0600` RSA-2048 host key at `<dirname(state)>/ssh_host_rsa_key` (or `NOVUS_AGENT_SSH_HOST_KEY_FILE`). `handleSession` accepts **SFTP subsystem only** (no shell or exec). |
| **`panel_command_worker`** | outbound | Enabled when `NOVUS_AGENT_PANEL_URL` + (`NOVUS_AGENT_PANEL_TOKEN` or shared secret) are set. Pulls/acks `scheduler.task.execute`, `backup.dispatch` (`backup.dispatch.durable.v1`), and `monitoring.probe.execute`. |

## gRPC Services (5 Services, 143 Proto RPCs)

| Service | Proto File | Implemented / Total | Notes |
| --- | --- | ---: | --- |
| `NovusAgent` | `proto/novus.proto` | 31 / 31 | Telemetry, OS lifecycle, snapshots, Ubuntu Pro, WAN billing, Docker, PTY, pairing, self-update, `ExecuteWebsiteIntent`, DB artifacts |
| `InstanceService` | `proto/novus.proto` | 24 / 24 | Create/install/reinstall, preserving reinstall receipts, cross-node transfer lifecycle, port check/allocate |
| `BackupService` | `proto/novus.proto` | 4 / 4 | Backup orchestration RPCs |
| `NovusRuntimeSurface` | `proto/novus_runtime_surface.proto` | 78 / 78 | Inventory, federation placement/dispatch, port intents/blocklist, libvirt VMs, Compose, VFS, ContainerFS, SSL metadata, containers/images |
| `NovusFileSystem` | `proto/novus_fs.proto` | **1 / 6** | Registered and advertised in health, but only `ReadFileStream` is implemented; the remaining 5 RPCs return `Unimplemented` |

See [gRPC RPC & Signed Intent Reference](REFERENCE_RPC_AND_INTENTS.md) for the complete table.

## Internal Modules (`internal/modules/`)

8 live application modules:

1. **`backup_orchestration/application`** — backup execution coordination.
2. **`instance_lifecycle/application`** — create, preserving reinstall (with durable receipts under `<dirname(state)>/reinstall-receipts`), and cross-node instance transfer stages.
3. **`network`** — `traffic_collector`, `wan_detector`, `wan_history`.
4. **`novusagent/application`** — core agent application helpers.
5. **`os_lifecycle/application`** — APT updates, major distro upgrades, snapshots, packages, runtimes, maintenance health, Ubuntu Pro, reboot, policy (`/etc/novus/os_lifecycle_policy.json`).
6. **`runtime_surface/application`** — inventory + libvirt, Compose discovery/control, federation placement/dispatch, network port intents & blocklist, VM CRUD/snapshots/quotas/console metadata.
7. **`transport_websocket_console/application`** — WebSocket console session orchestration.
8. **`update_manager/application`** — self-update from `SGC-NOVUS/agent` releases with SHA-256 `checksums.txt`, `.bak` rollback, and `systemctl restart novus-agent` (`linux/amd64` and `linux/arm64` only).

## Shared Packages (`pkg/`)

- **`pkg/acme`** — 12h certificate auto-renewal daemon and Cloudflare DNS challenge support.
- **`pkg/cloudvfs`** — chunked cloud backup, isolated restore drill, OAuth (`NOVUS_ID_ISSUER`, `NOVUS_ID_OAUTH_CLIENT_ID`), local vault mirror (`/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS`).
- **`pkg/docker`** — container CRUD, logs, tar FS, matrix install, port allocator, reinstall, transfer (defaults `OTEL_SDK_DISABLED=true`).
- **`pkg/logs`** — log collection helpers.
- **`pkg/matrix`** — matrix template deployer.
- **`pkg/nginx`** — **24 presets**, **4 templates**, **3 HTML error assets**, PHP-FPM watchdog, and `conflicts.go` (`server_name`, `default_server`, `limit_req_zone` conflict guard).
- **`pkg/sitebackup`** — host website backup, restore, and webroot switch.
- **`pkg/supervisor`** — Supervisor program/venv management.
- **`pkg/vfs`** — `scoped_runtime` vs `host_admin` resolver, symlink-hardened `resolvePath()`, chunked upload sessions (2h TTL), hardened archive extraction.

## PTY Security & Environment

- **Default allowed shells (`config.go:143`, 10 paths):** `/bin/bash`, `/bin/sh`, `/usr/bin/bash`, `/usr/bin/sh`, `/bin/zsh`, `/usr/bin/zsh`, `/bin/dash`, `/usr/bin/dash`, `/bin/ash`, `/usr/bin/ash`.
- **Sanitized host env passed into PTY (`sanitizedPTYEnv()`):** `PATH`, `HOME`, `TERM`, `LANG`, `USER`, `LOGNAME` (minimum allowlist).
- **Session log path:** `/var/log/novus/containers/{id}/{timestamp}.log`.

## Systemd Integration (`sd_notify`)

`internal/grpcserver/server.go` sends `READY=1` after listeners bind, sends `WATCHDOG=1` pings at half of `WATCHDOG_USEC` (fallback 30s), and supports graceful shutdown (`STOPPING=1`). Use `Type=notify` and `WatchdogSec=30` in systemd units (as generated by `dist/install-novus-agent.sh` and `release-public.yml`).
