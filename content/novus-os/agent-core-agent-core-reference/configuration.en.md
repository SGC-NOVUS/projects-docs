---
id: agent-core-configuration
cluster: novus-os
category: agent-core-agent-core-reference
order: 40
status: active
version: 0.8.1-dev
title: Agent-Core Configuration Reference
description: Complete environment variable reference for novus-agent v0.8.1-dev, including
  listeners, TLS/mTLS, security, VFS, feature flags, VM quotas, cloudvfs, ACME, and
  deprecated aliases.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/CONFIGURATION.md
managed_by: sync_private_docs
---
# Agent-Core Configuration Reference

All daemon settings are read exclusively from environment variables (`internal/config/config.go` plus subsystem readers). There is **no** YAML/JSON config file for daemon settings.

> **Important note on `NOVUS_AGENT_RESOURCE_PROFILE`:** The `novus-agent` Go binary does **not** read `NOVUS_AGENT_RESOURCE_PROFILE`. That variable is interpreted by the systemd drop-in wrapper (`/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf`) created by `novus-installer`.

## 1. Listeners, TLS/mTLS & IPC

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOVUS_AGENT_GRPC_LISTEN` | `:9443` | TLS 1.3 gRPC listener address |
| `NOVUS_AGENT_HTTP_LISTEN` | `127.0.0.1:8080` | Compatibility HTTP/WS/Probes loopback listener (do not expose publicly) |
| `NOVUS_AGENT_UNIX_SOCKET` | `/run/novus/agent.sock` | Compatibility Unix IPC socket (`agent.ping`, `ping`, `status` only) |
| `NOVUS_AGENT_IPC_GROUP` | `novus-panel` | Socket group owner (`0660`; dir `0750`). `www-data` is rejected; falls back to `0600` if group is absent |
| `NOVUS_AGENT_SSH_LISTEN` | `:2022` | SFTP-only SSH compatibility listener |
| `NOVUS_AGENT_SSH_HOST_KEY_FILE` | `<dirname(state)>/ssh_host_rsa_key` | Persistent RSA-2048 host key (`0600`) |
| `NOVUS_AGENT_TLS_CERT` | `/etc/novus/tls/agent.crt` | gRPC server certificate |
| `NOVUS_AGENT_TLS_KEY` | `/etc/novus/tls/agent.key` | gRPC server private key |
| `NOVUS_AGENT_GRPC_CLIENT_CA` | *(unset)* | PEM trust bundle enabling mandatory **mTLS** (`RequireAndVerifyClientCert`, TLS 1.3) including on health and pairing RPCs |
| `NOVUS_AGENT_TLS_AUTOGEN_DIR` | `/etc/novus/tls` | Auto-generated/rotated self-signed ECDSA P-256 cert directory (used only when `NOVUS_AGENT_GRPC_CLIENT_CA` is unset) |
| `NOVUS_AGENT_WS_ALLOWED_ORIGINS` | derived from `NOVUS_AGENT_PANEL_URL` + `http://127.0.0.1,http://localhost` | Comma-separated WebSocket `Origin` allowlist (also dynamically synced via `x-novus-ws-allowed-origins` gRPC metadata) |

## 2. Dedicated HTTPS VFS Upload Listener (All-or-Nothing)

Disabled unless **all four** core settings are populated:

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOVUS_AGENT_UPLOAD_HTTPS_URL` | *(unset)* | Public `https://` URL ending in `/api/v1/vfs/stream-upload` |
| `NOVUS_AGENT_UPLOAD_HTTP_LISTEN` | *(unset)* | Explicit `host:port` bind address |
| `NOVUS_AGENT_UPLOAD_TLS_CERT` | *(unset)* | TLS certificate (must not be group/world-writable) |
| `NOVUS_AGENT_UPLOAD_TLS_KEY` | *(unset)* | TLS private key (must be `0600` — no group/other bits) |
| `NOVUS_AGENT_UPLOAD_ALLOWED_ORIGINS` | *(empty)* | Exact allowed Panel `Origin` list |

## 3. State, Pairing, Security & Licensing

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOVUS_AGENT_STATE_FILE` | `/etc/novus/agent.yaml` | AES-256-GCM encrypted pairing state file (deprecated alias: `NOVUS_AGENT_STATE_PATH`) |
| `NOVUS_AGENT_STATE_ENCRYPTION_KEY` | *(empty)* | Encryption key for `agent.yaml` (required in production) |
| `NOVUS_AGENT_PAIRING_TOKEN_TTL_MINUTES` | `15` | Pairing token TTL (values `< 1` revert to `15`) |
| `NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS` | `15` | Maximum clock skew for HMAC-signed requests |
| `NOVUS_AGENT_RATE_LIMIT_PER_MINUTE` | `600` | Per-panel request rate limit |
| `NOVUS_AGENT_RATE_LIMIT_BURST` | `120` | Token-bucket burst capacity |
| `NOVUS_AGENT_AUDIT_LOG_ENABLED` | `true` | Structured JSON-lines security audit logging to stderr |
| `NOVUS_AGENT_INGRESS_SIGNING_SECRET` | *(unset)* | Separate secret for SFTP ingress signing (falls back to `NOVUS_AGENT_SHARED_SECRET` / `AGENT_SHARED_SECRET`) |
| `NOVUS_AGENT_SHARED_SECRET` | *(unset)* | Shared master secret compatibility env (legacy alias: `AGENT_SHARED_SECRET`) |
| `NOVUS_LICENSE_ENFORCEMENT` | `off` | `off` (unset) disables commercial license checks; `on` or any other non-empty value enforces Ed25519 license verification |
| `NOVUS_AGENT_LICENSE_FILE` | `/etc/novus/secrets/novus-license.token` | Path to Ed25519 license token file |

## 4. VFS, Runtime, Docker, Backups & Telemetry

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOVUS_AGENT_DOCKER_SOCKET` | `/var/run/docker.sock` | Docker Engine socket path |
| `NOVUS_AGENT_VFS_POLICY_MODE` | `scoped_runtime` | `scoped_runtime` (volume roots only) or `host_admin` (`/` — explicit only, emits warning) |
| `NOVUS_AGENT_VFS_SCOPED_ROOTS` | `/var/lib/novus/volumes/games,/var/lib/novus/volumes/service,/var/lib/novus/volumes/web` | Allowed roots in `scoped_runtime` mode (deprecated alias: `NOVUS_AGENT_VFS_ALLOWED_ROOTS`) |
| `NOVUS_AGENT_VFS_UPLOAD_DIR` | `/var/lib/novus/uploads` | Staging dir for resumable uploads |
| `NOVUS_AGENT_VFS_WORK_DIR` | `/var/lib/novus/work` | Scratch dir for archive/file operations |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_ARCHIVE_BYTES` | `536870912` (512 MiB) | Max compressed archive size |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRIES` | `10000` | Max archive entry count |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRY_BYTES` | `1073741824` (1 GiB) | Max single uncompressed file size |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_OUTPUT_BYTES` | `4294967296` (4 GiB) | Max total uncompressed extraction size |
| `NOVUS_AGENT_VFS_UPLOAD_MAX_BYTES` | `10737418240` (10 GiB) | Max VFS upload session size |
| `NOVUS_AGENT_VFS_UPLOAD_MAX_CHUNK_BYTES` | `4194304` (4 MiB) | Max single upload chunk size |
| `NOVUS_AGENT_SSL_CERT_DIR` | `/etc/novus/certs` | Managed SSL certificate directory |
| `NOVUS_AGENT_BACKUP_DIR` | `/var/lib/novus/backups` | Local backup workspace |
| `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` | `/` | Mount point sampled for disk telemetry |
| `OTEL_SDK_DISABLED` | `true` (defaulted inside Docker wrapper) | Controls OpenTelemetry SDK inside containers |

## 5. PTY Shell Controls

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOVUS_AGENT_PTY_SHELL` | `/bin/bash` | Default interactive shell |
| `NOVUS_AGENT_PTY_CWD` | `/` | Default working directory |
| `NOVUS_AGENT_PTY_ALLOWED_SHELLS` | 10 paths (`/bin` and `/usr/bin` for `bash`, `sh`, `zsh`, `dash`, `ash`) | Allowed PTY executables |

## 6. Reinstall & Cross-Node Instance Transfer Feature Flags

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` | **`true`** | Enables preserving reinstall execution |
| `NOVUS_AGENT_INSTANCE_TRANSFER_EXPORT_ENABLED` | **`false`** | Source export stream stage |
| `NOVUS_AGENT_INSTANCE_TRANSFER_STAGE_ENABLED` | **`false`** | Destination staging |
| `NOVUS_AGENT_INSTANCE_TRANSFER_PUBLISH_ENABLED` | **`false`** | Publish transferred volume |
| `NOVUS_AGENT_INSTANCE_TRANSFER_CONTAINER_ENABLED` | **`false`** | Prepare/activate transferred container |
| `NOVUS_AGENT_INSTANCE_TRANSFER_RETURN_STAGE_ENABLED` | **`false`** | Return-transfer staging |
| `NOVUS_AGENT_INSTANCE_TRANSFER_RETURN_APPLY_ENABLED` | **`false`** | Return-transfer apply |
| `NOVUS_AGENT_INSTANCE_TRANSFER_BRIDGE_ENABLED` | **`false`** | Transfer bridge transport |
| `NOVUS_AGENT_INSTANCE_TRANSFER_LOOPBACK_TCP_ENABLED` | **`false`** | Loopback TCP transfer mode |

## 7. VM Quotas, Console Visibility & Placement (`runtime_surface`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOVUS_VM_TEMPLATE_MAX_VCPU` | policy default | Max vCPU per templated VM |
| `NOVUS_VM_TEMPLATE_MAX_MEMORY_MIB` | policy default | Max RAM (MiB) per templated VM |
| `NOVUS_VM_TEMPLATE_MAX_DISK_MIB` | policy default | Max disk (MiB) per templated VM |
| `NOVUS_VM_TEMPLATE_MAX_VMS` | policy default | Max templated VMs on node |
| `NOVUS_VM_SNAPSHOT_MAX_PER_VM` | policy default | Max snapshots per VM |
| `NOVUS_VM_TEMPLATE_QUOTA_POLICY_PATH` | `/etc/novus/runtime-vm-quota-policy.json` | Override path for VM quota policy JSON |
| `NOVUS_VM_CONSOLE_PREFERRED_ENDPOINT_KIND` | policy default | Preferred VM console endpoint kind |
| `NOVUS_VM_CONSOLE_EXPOSE_GRAPHICS_ENDPOINTS` | policy default | Expose graphics console endpoints |
| `NOVUS_VM_CONSOLE_ENDPOINT_VISIBILITY_PROFILE` | policy default | Visibility filter for console metadata |
| `NOVUS_PLACEMENT_DISK_PATH` | `/` | Disk path evaluated for federation placement |
| `NOVUS_NODE_TAGS` | *(empty)* | Comma-separated placement tags advertised by node |

## 8. Outbound Panel Worker, Cloud OAuth, ACME & Systemd

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOVUS_AGENT_PANEL_URL` | *(empty)* | Panel base URL for `panel_command_worker` and fallback WS origin |
| `NOVUS_AGENT_PANEL_TOKEN` | *(empty)* | Optional Panel bearer token for `panel_command_worker` |
| `NOVUS_ID_ISSUER` | *(empty)* | OIDC issuer URL used by `pkg/cloudvfs` OAuth flows |
| `NOVUS_ID_OAUTH_CLIENT_ID` | *(empty)* | OAuth client ID used by `pkg/cloudvfs` |
| `NOVUS_CLOUDFLARE_API_TOKEN` | *(empty)* | Cloudflare DNS API token for `pkg/acme` (fallbacks: `CLOUDFLARE_API_TOKEN`, `CF_API_TOKEN`) |
| `NOTIFY_SOCKET` | *(systemd)* | Unix socket path used by `sd_notify` (`READY=1`, `WATCHDOG=1`) |
| `WATCHDOG_USEC` | *(systemd)* | Watchdog interval in microseconds; daemon pings at `WATCHDOG_USEC / 2` (fallback 30s) |
| `PORT` | *(unset)* | Generic runtime fallback port checked in specific helper paths |

## 9. `novus-grpc-probe` Diagnostic Variables

Used as defaults when CLI flags are omitted on `novus-grpc-probe`:

- `NOVUS_AGENT_GRPC_ENDPOINT` (`-endpoint`, default `127.0.0.1:9443`)
- `NOVUS_PANEL_UUID` (`-panel-uuid`)
- `AGENT_SHARED_SECRET` (`-master-secret`)
- `NOVUS_LOCAL_AGENT_ID` (`-node-uuid`, default `local`)

## 10. Runtime Policy & State Files

| Path | Purpose |
| --- | --- |
| `/etc/novus/agent.yaml` | AES-256-GCM encrypted pairing state (`agent_uuid`, `panel_uuid`, master secret, pairing tokens) |
| `/etc/novus/os_lifecycle_policy.json` | OS update/maintenance policy |
| `/etc/novus/runtime-vm-quota-policy.json` | VM quota & console profile policy |
| `/etc/novus/vm-templates` | VM template directory |
| `/etc/novus/secrets/novus-license.token` | Ed25519 license token (when enforcement is enabled) |
| `<dirname(state)>/reinstall-receipts` | Durable preserving reinstall receipts |
| `/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS` | Local cloud-VFS vault mirror |

## 11. Deprecated Environment Aliases

| Deprecated Alias | Canonical Key | Behavior |
| --- | --- | --- |
| `NOVUS_AGENT_STATE_PATH` | `NOVUS_AGENT_STATE_FILE` | Canonical wins when both are set; logs deprecation warning |
| `NOVUS_AGENT_VFS_ALLOWED_ROOTS` | `NOVUS_AGENT_VFS_SCOPED_ROOTS` | Canonical wins; implies `scoped_runtime` if `NOVUS_AGENT_VFS_POLICY_MODE` is unset |
| `AGENT_SHARED_SECRET` | `NOVUS_AGENT_SHARED_SECRET` | Compatibility fallback |
