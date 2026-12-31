---
id: operator-runbook-nodes
cluster: novus-os
category: panel-core-panel-core-operators
order: 30
status: active
version: 0.12.1-dev
title: Runbook — Agent Pairing, mTLS & Updates
description: Day-2 runbook for attaching remote novus-agent nodes, enabling mTLS,
  sealing node gRPC credentials, checking GitHub releases, and triggering UpdateAgent.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/nodes-and-agent-updates.md
managed_by: sync_private_docs
---
# Runbook: Agent Pairing, mTLS & Updates

- **Prerequisites:** Remote Linux `amd64`/`arm64` node with `novus-agent` installed (see `agent-core/docs/DEPLOYMENT.md`), TCP `9443` reachable from `novus-panel`, NTP synchronized (`±15s`).
- **Risk:** Medium — updating an agent restarts `novus-agent` briefly (existing containers stay running).

## 1. Enable mTLS & Generate Pairing Token (On Node)

```bash
# Verify /etc/novus/novus-agent.env includes NOVUS_AGENT_GRPC_CLIENT_CA, cert, and key
sudo systemctl status novus-agent --no-pager
sudo novus-agent generate-pairing-token --ttl-minutes 15
```

## 2. Register & Seal Node in Panel

1. Open **Infrastructure → Nodes → Add Node**.
2. Enter hostname (`node2.domain.com`), port (`9443`), TLS server name, and the one-time `npair_...` token.
3. Verify the node transitions to `online` and responds to telemetry polling (`agent_healthcheck_tick`).
4. Audit and seal node credentials if migrating or importing legacy nodes:

```bash
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel audit-node-credentials
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel seal-node-grpc-secrets --apply
```

## 3. Upgrading Agents (`UpdateAgent`, `2674232`)

1. Open **Infrastructure → Nodes**, select the node, and click **Check for Updates** (queries `SGC-NOVUS/agent` GitHub Releases).
2. Review compatibility against your `panel-core` version (currently `0.12.1-dev` ↔ `agent-core` `v0.8.1-dev`).
3. Click **Update Agent**. `novus-agent` downloads the binary and `checksums.txt`, verifies SHA-256, writes a `.bak` rollback copy, replaces `/usr/local/bin/novus-agent`, and restarts `novus-agent`.

## 4. Verification

```bash
sudo novus-agent version
sudo novus-agent pairing-status
```

Check node health in **Infrastructure → Nodes** (`online`, fresh telemetry timestamp).

## 5. Rollback

If an agent update fails to come back online, SSH to the node, restore `/usr/local/bin/novus-agent.bak` to `/usr/local/bin/novus-agent`, verify `0755`, and execute `systemctl restart novus-agent`.
