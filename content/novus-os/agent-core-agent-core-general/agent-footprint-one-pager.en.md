---
id: agent-core-footprint-one-pager
cluster: novus-os
category: agent-core-agent-core-general
order: 120
status: active
version: 0.8.1-dev
title: NOVUS Agent Footprint One-Pager
description: Concise resource footprint, security profile, and operational profile
  summary for novus-agent data-plane nodes.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/AGENT_FOOTPRINT_ONE_PAGER.md
managed_by: sync_private_docs
---
# NOVUS Agent Footprint One-Pager

`novus-agent` is a lightweight Go **data-plane** daemon ("hands and feet") that runs on managed Linux nodes and connects to `novus-panel` over TLS 1.3 / mTLS gRPC.

## Footprint Snapshot (`v0.8.1-dev`)

- **Runtime:** Single static Go binary (`CGO_ENABLED=0`, `linux/amd64` and `linux/arm64`); no PHP, Node.js, Python, or database required on managed nodes.
- **Unstripped local build reference:** ~32 MiB; stripped release builds (`-ldflags="-s -w"`) are smaller.
- **Zero daemon config files:** Configured via environment variables (`/etc/novus/novus-agent.env`); encrypted pairing state stored in `/etc/novus/agent.yaml`.

## Systemd Resource Profiles

Applied via `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf` (provisioned by `novus-installer` using `NOVUS_AGENT_RESOURCE_PROFILE` in `/etc/novus/novus-agent.env`):

| Profile | `MemoryMax` | `CPUQuota` | `TasksMax` | Typical Fit |
| --- | --- | --- | --- | --- |
| `tiny` | `128M` | `20%` | `1024` | Small VPS / edge nodes |
| `standard` *(default)* | `256M` | `40%` | `2048` | General web & game nodes |
| `performance` | `512M` | `80%` | `4096` | High-density Docker / backup nodes |

*(Note: `NOVUS_AGENT_RESOURCE_PROFILE` is consumed by the systemd drop-in wrapper, not by the `novus-agent` Go binary itself.)*

## Security Summary

- Mandatory TLS 1.3 with optional mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`).
- HMAC-SHA256 signing, `±15s` clock window, replay guard, per-panel rate limit (`600/min`, burst `120`), JSON-lines audit logs.
- Default `scoped_runtime` VFS containment under `/var/lib/novus/volumes/{games,service,web}`.
- SFTP-only SSH compatibility listener (`:2022`) — no interactive shell or exec exposure.
