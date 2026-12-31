---
id: agent-core-pairing
cluster: novus-os
category: agent-core-agent-core-operations
order: 70
status: active
version: 0.8.1-dev
title: Node Pairing & State Management
description: Complete guide to pairing novus-agent with novus-panel using one-time
  UUIDv7 tokens, read-only status inspection, encrypted agent.yaml state, secret rotation,
  and unclaim.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/PAIRING.md
managed_by: sync_private_docs
---
# Node Pairing & State Management

Pairing binds a `novus-agent` instance (`agent_uuid`, RFC 9562 UUIDv7) to a single `novus-panel` control plane (`panel_uuid`, UUIDv7) and establishes the shared master secret used for HMAC-SHA256 authentication.

## Encrypted State File (`agent.yaml`)

`internal/agentstate` persists pairing state at `NOVUS_AGENT_STATE_FILE` (default `/etc/novus/agent.yaml`, `0600`) inside an **AES-256-GCM encrypted YAML envelope** keyed by `NOVUS_AGENT_STATE_ENCRYPTION_KEY`.

Stored state includes:

- `agent_uuid` (UUIDv7)
- `panel_uuid` (empty until paired)
- Master secret (for HMAC-SHA256 verification)
- SHA-256 hashed one-time pairing tokens with expiration timestamps

> **Warning:** If `NOVUS_AGENT_STATE_ENCRYPTION_KEY` is lost or changed without decrypting/migrating `agent.yaml`, the agent cannot load its existing pairing state. Always store the key in a secret manager or off-host backup.

## Generating a Pairing Token

```bash
sudo novus-agent generate-pairing-token --ttl-minutes 15
```

- **Flag:** `--ttl-minutes` (defaults to `NOVUS_AGENT_PAIRING_TOKEN_TTL_MINUTES`, fallback `15`; values `< 1` reset to `15`).
- **Stdout:** Raw one-time token formatted as `npair_<uuidv7>_<base64>`.
- **Stderr:** Metadata summary (`agent_uuid`, `expires_at`, `ttl`).
- Only the **SHA-256 hash** of the token is written to `agent.yaml`. Once consumed by `PairNode`, the token is invalidated immediately.

## Checking Pairing Status (Read-Only)

```bash
sudo novus-agent pairing-status
```

Outputs JSON without modifying state or printing any secret/token:

```json
{
  "agent_uuid": "019...",
  "panel_uuid": "019...",
  "paired": true
}
```

## Pairing Flow (`NovusAgent.PairNode`)

1. Operator generates a token on the node and submits it with `node1.domain.com:9443` in `novus-panel`.
2. `PairNode` is one of two deliberately unsigned gRPC exceptions (mTLS client cert still applies when `NOVUS_AGENT_GRPC_CLIENT_CA` is set).
3. The agent validates the token hash, expiration, and UUIDv7 `panel_uuid`, persists the Panel lock + master secret into encrypted `agent.yaml`, and returns the bound `agent_uuid`.
4. All subsequent privileged RPCs verify `x-panel-uuid` matches the locked `panel_uuid`.

## Secret Rotation & Unclaim

- **`NovusAgent.RotateMasterSecret`:** Signed RPC allowing `novus-panel` to rotate the HMAC master secret in place without unpairing.
- **`NovusAgent.UnclaimNode`:** Signed RPC clearing the `panel_uuid` lock so the node can be paired with another Panel instance.
- **Local pre-pairing:** When bootstrapped on the Panel host via `novus-installer`, Step 14 writes `agent.yaml` directly and seals the matching row into `panel_nodes` (no manual token needed).
