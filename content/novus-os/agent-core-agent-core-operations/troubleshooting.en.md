---
id: agent-core-troubleshooting
cluster: novus-os
category: agent-core-agent-core-operations
order: 110
status: active
version: 0.8.1-dev
title: Agent-Core Troubleshooting
description: Operational triage playbook using novus-grpc-probe, journalctl, pairing
  checks, mTLS verification, clock-skew fixes, and Nginx conflict recovery.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/TROUBLESHOOTING.md
managed_by: sync_private_docs
---
# Agent-Core Troubleshooting

## Core Diagnostic Commands

```bash
# Service health and structured audit logs
sudo systemctl status novus-agent --no-pager
sudo journalctl -u novus-agent -n 120 --no-pager

# Read-only pairing state & binary version
sudo novus-agent pairing-status
novus-agent version

# Loopback HTTP health
curl -i http://127.0.0.1:8080/api/v1/health

# Unix socket permissions
ls -la /run/novus/agent.sock

# End-to-end signed gRPC probe (adjust paths/secrets from your secret store)
novus-grpc-probe \
  -endpoint 127.0.0.1:9443 \
  -panel-uuid "<PANEL_UUID>" \
  -master-secret "<SHARED_SECRET>" \
  -mode all \
  -tls-ca /etc/novus/tls/ca.crt \
  -tls-server-name localhost \
  -tls-client-cert /etc/novus/tls/panel-client.crt \
  -tls-client-key /etc/novus/tls/panel-client.key \
  -insecure=false
```

## Common Issues & Fixes

### 1. Service restarts repeatedly under systemd

- Check `journalctl -u novus-agent` for startup errors:
  - `grpc_client_ca_read_failed` / `grpc_client_ca_invalid`: verify `NOVUS_AGENT_GRPC_CLIENT_CA` points to a readable PEM bundle.
  - `grpc_mtls_server_keypair_invalid` / `grpc_server_keypair_invalid`: verify cert and key match and are readable.
  - `upload_https_listener_config_incomplete`: either configure all 4 `NOVUS_AGENT_UPLOAD_*` vars or leave all 4 unset.
  - `upload_tls_key_permissions_insecure`: run `chmod 0600` on `NOVUS_AGENT_UPLOAD_TLS_KEY`.
- Confirm `WatchdogSec=30` matches `Type=notify` (not `Type=simple` if you expect systemd readiness gating).

### 2. Signature verification failures / clock skew / replay rejected

- Confirm NTP synchronization on both `novus-panel` and `novus-agent` (`timedatectl status`). The default clock window is `±15s` (`NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS`).
- Verify `x-panel-uuid` matches `panel_uuid` returned by `sudo novus-agent pairing-status`.
- If the master secret rotated inconsistently, verify `/etc/novus/agent.yaml` and sealed node credentials inside `novus-panel`.

### 3. `NOVUS_AGENT_STATE_ENCRYPTION_KEY` / state load error

- Note: legacy error text references "config" — remember `novus-agent` has no YAML config file; set `NOVUS_AGENT_STATE_ENCRYPTION_KEY` in `/etc/novus/novus-agent.env` and restore the matching key if migrating `/etc/novus/agent.yaml`.

### 4. `NovusFileSystem` RPC returns `Unimplemented`

- Only `ReadFileStream` is implemented on `NovusFileSystem`. Switch client calls to `NovusRuntimeSurface.Vfs*` or `ContainerFs*`.

### 5. Nginx conflict guard rejects vhost apply

- Read the error message naming the colliding `server_name`, `default_server`, or `limit_req_zone`.
- Search active configs: `sudo grep -rn "server_name\|default_server\|limit_req_zone" /etc/nginx/sites-enabled/ /etc/nginx/conf.d/`.
- Remove or deduplicate the conflicting directive, run `sudo nginx -t`, and re-apply from `novus-panel`.

### 6. `UpdateAgent` fails with `unsupported_platform` or checksum error

- Self-update supports only `linux/amd64` and `linux/arm64`.
- Confirm outbound HTTPS access to GitHub Releases and verify disk space in `/usr/local/bin/` (the updater stores a `.bak` rollback copy before replacing the binary).

### 7. Monitoring `ping` probe fails

- Verify the system `ping` binary is installed and ICMP egress/capabilities are permitted for the daemon on the node.
