---
id: agent-core-hosting-pitch
cluster: novus-os
category: agent-core-agent-core-general
order: 130
status: active
version: 0.8.1-dev
title: Hosting Provider Summary Block
description: Short partner-ready overview of novus-agent deployment efficiency, isolation,
  and resource limits.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/HOSTING_PROVIDER_PITCH_BLOCK.md
managed_by: sync_private_docs
---
# Hosting Provider Summary Block

Deploy **NOVUS-OS** workloads on bare-metal or VPS nodes using a single static Go **data-plane** binary (`novus-agent`, `linux/amd64` and `linux/arm64`) — no interpreter runtime or local database required on compute nodes.

- **Predictable cgroup caps (via systemd drop-in):** `tiny` (`128M` RAM / `20%` CPU / `1024` tasks), `standard` (`256M` / `40%` / `2048`), `performance` (`512M` / `80%` / `4096`).
- **Defense-in-depth transport:** TLS 1.3 / mTLS gRPC, HMAC-SHA256 request signatures, replay protection, token-bucket rate limiting, and structured audit logs.
- **Strict filesystem boundary:** Default `scoped_runtime` confinement to `/var/lib/novus/volumes/{games,service,web}` with symlink-escape protection and SFTP-only file ingress.
- **Safe self-updates:** SHA-256 verified updates (`checksums.txt`) with `.bak` rollback via `UpdateAgent`.
