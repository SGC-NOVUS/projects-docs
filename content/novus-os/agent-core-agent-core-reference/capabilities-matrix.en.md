---
id: agent-core-capabilities-matrix
cluster: novus-os
category: agent-core-agent-core-reference
order: 55
status: active
version: 0.8.1-dev
title: Agent Capabilities & Default Flags Matrix
description: Clear inventory of active, disabled-by-default, preview-only, and unimplemented
  capabilities in novus-agent v0.8.1-dev.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/CAPABILITIES_MATRIX.md
managed_by: sync_private_docs
---
# Agent Capabilities & Default Flags Matrix

This table records the exact out-of-the-box status of `novus-agent` (`v0.8.1-dev`) subsystems so operators and integrators know what works immediately, what requires explicit opt-in, and what is still a stub.

| Surface / Feature | Default Status | Controlling Flag / Source | Notes |
| --- | --- | --- | --- |
| `NovusAgent` (31 RPCs) | **Enabled** | `proto/novus.proto` | Telemetry, OS updates/snapshots, Ubuntu Pro, WAN billing, Docker, PTY, pairing, `UpdateAgent`, `ExecuteWebsiteIntent`, DB artifacts |
| `InstanceService` core & ports | **Enabled** | `proto/novus.proto` | Create, install, reinstall, `CheckPorts`, `AllocatePorts` |
| Preserving reinstall execution | **Enabled (`true`)** | `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` | Durable receipts under `<dirname(state)>/reinstall-receipts` |
| Cross-node instance transfer (8 stages) | **Disabled (`false`)** | `NOVUS_AGENT_INSTANCE_TRANSFER_{EXPORT,STAGE,PUBLISH,CONTAINER,RETURN_STAGE,RETURN_APPLY,BRIDGE,LOOPBACK_TCP}_ENABLED` | Enable only the required stages consistently on source and destination nodes |
| `BackupService` (4 RPCs) | **Enabled** | `proto/novus.proto` | Backup orchestration |
| `NovusRuntimeSurface` (78 RPCs) | **Enabled** | `proto/novus_runtime_surface.proto` | Inventory, Compose, VM CRUD/snapshots, federation, VFS, ContainerFS, SSL metadata, containers/images |
| `NovusFileSystem.ReadFileStream` | **Enabled** | `proto/novus_fs.proto` | Streaming read only |
| `NovusFileSystem` (other 5 RPCs) | **Unimplemented stub** | `file_system_service.go` | `ListDirectory`, `GetFileInfo`, `DeleteFile`, `SetPermissions`, `WriteFileStream` return `Unimplemented` |
| `NetworkRemediatePlan/Apply/Rollback` | **Preview-only** | `NETWORK_GUEST_REMEDIATION_RUNBOOK.md` | Follow the preview-only runbook before mutating guest networking |
| `matrix.deploy` intent | **Enabled (signed gRPC only)** | `ipc_policy.go` | Allowed via `ExecuteWebsiteIntent`; denied on unsigned Unix IPC |
| `NOVUS_AGENT_VFS_POLICY_MODE` | **`scoped_runtime`** | `config.go` | Confined to `/var/lib/novus/volumes/{games,service,web}`; `host_admin` requires explicit opt-in |
| Dedicated HTTPS VFS Upload | **Disabled** | All 4 `NOVUS_AGENT_UPLOAD_*` vars | Must set URL, listen addr, cert, and key together |
| License enforcement | **Disabled (`off`)** | `NOVUS_LICENSE_ENFORCEMENT` | Set `on` to enforce Ed25519 license tokens |
| SSH listener (`:2022`) | **SFTP-only** | `internal/sshserver/server.go` | Interactive shell and `exec` handlers are not dispatched |
| `panel_command_worker` | **Conditional** | `NOVUS_AGENT_PANEL_URL` + token/secret | Pulls scheduler, durable backup, and monitoring probe commands |
| `UpdateAgent` self-update | **Linux `amd64`/`arm64` only** | `internal/modules/update_manager/` | Verifies SHA-256, keeps `.bak` rollback, restarts systemd unit |
