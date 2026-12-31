---
id: agent-core-getting-started
cluster: novus-os
category: agent-core-agent-core-getting-started
order: 20
status: active
version: 0.8.1-dev
title: Getting Started with NOVUS Agent
description: Quick step-by-step path to installing, configuring, starting, verifying,
  and pairing novus-agent on a Linux node.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/getting-started/README.md
managed_by: sync_private_docs
---
# Getting Started with NOVUS Agent

This guide takes you from a fresh Linux node (`amd64` or `arm64`) to a running, paired `novus-agent` ready to accept signed gRPC commands from `novus-panel`.

> **Note:** On the primary control-plane host, `novus-installer` installs and pre-pairs the local `novus-agent` automatically. Use this guide when attaching **additional remote nodes** or installing the daemon standalone.

## Prerequisites

- Linux `amd64` or `arm64` host with `root` access and `systemd`.
- Docker daemon (`/var/run/docker.sock`) for container/instance management.
- Optional host utilities depending on enabled features: `nginx`, `ufw`, `fail2ban-client`, `virsh` (for libvirt VMs), `mysql`/`mysqldump` (for database intents), `ping` (ICMP monitoring probes), `crontab`.
- Network reachability between `novus-panel` and the agent's gRPC port (`9443/tcp` default).

## 1. Install the Verified Binary

```bash
export NOVUS_AGENT_STATE_ENCRYPTION_KEY="$(openssl rand -hex 32)"
export NOVUS_AGENT_GRPC_LISTEN=":9443"
export NOVUS_AGENT_PANEL_URL="https://panel.domain.com"

bash <(curl -fsSL https://github.com/SGC-NOVUS/agent/releases/download/v0.8.1-dev/install-novus-agent.sh)
```

The script downloads `novus-agent-linux-{amd64,arm64}` and `checksums.txt`, verifies the SHA-256 checksum, installs `/usr/local/bin/novus-agent`, creates `/etc/novus/novus-agent.env` (`0600`), and writes a `Type=notify` / `WatchdogSec=30` systemd unit.

## 2. Enable mTLS (Recommended for Production)

Before enabling the daemon in production, provision the Panel client CA bundle and server certificate/key under `/etc/novus/tls/` and set in `/etc/novus/novus-agent.env`:

```ini
NOVUS_AGENT_GRPC_CLIENT_CA=/etc/novus/tls/ca.crt
NOVUS_AGENT_TLS_CERT=/etc/novus/tls/agent.crt
NOVUS_AGENT_TLS_KEY=/etc/novus/tls/agent.key
```

Without `NOVUS_AGENT_GRPC_CLIENT_CA`, `novus-agent` uses server-side TLS 1.3 (auto-generating and rotating a self-signed certificate if absent).

## 3. Start and Verify

```bash
sudo systemctl enable --now novus-agent
sudo systemctl status novus-agent --no-pager
novus-agent version
curl -sfS http://127.0.0.1:8080/api/v1/health
```

## 4. Pair with `novus-panel`

Generate a one-time pairing token on the node:

```bash
sudo novus-agent generate-pairing-token --ttl-minutes 15
```

Paste the printed `npair_<uuidv7>_<b64>` token and the node's endpoint (`node1.domain.com:9443`) into **`novus-panel` → Infrastructure → Nodes → Add Node**.

Check pairing state (read-only):

```bash
sudo novus-agent pairing-status
```

For full details, see [Deployment](../DEPLOYMENT.md), [Pairing](../PAIRING.md), and [Configuration](../CONFIGURATION.md).
