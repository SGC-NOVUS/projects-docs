---
id: agent-core-deployment
cluster: novus-os
category: agent-core-agent-core-operations
order: 60
status: active
version: 0.8.1-dev
title: Deployment, Upgrades & Systemd Operations
description: Production deployment guide for novus-agent with SHA-256 verification,
  Type=notify systemd unit, resource profiles, prerequisites, backup checklist, and
  UpdateAgent self-update.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/DEPLOYMENT.md
managed_by: sync_private_docs
---
# Deployment, Upgrades & Systemd Operations

`novus-agent` runs as `root` on each managed Linux node (`linux/amd64` or `linux/arm64`) because it manages Docker containers, Nginx configurations, UFW, Fail2Ban, libvirt VMs, APT packages, systemd services, and scoped persistent volumes.

## OS Prerequisites

Install required host packages depending on which subsystems you use:

- **Core:** `ca-certificates`, `curl`, `openssl`, `systemd`, `docker.io` (or Docker Engine providing `/var/run/docker.sock`)
- **Websites / SSL:** `nginx`, `php-fpm` (for classic host sites), `supervisor`
- **Firewall / Intrusion:** `ufw`, `fail2ban` (`fail2ban-client`)
- **Monitoring probes:** `ping` (ICMP allowed), DNS resolver
- **Database intents:** `mysql` / `mysqldump` (and/or `psql` / `pg_dump`)
- **Virtualization (optional):** `libvirt-clients` (`virsh`)
- **Cron:** `cron` (`crontab`)

## Standard Installation (SHA-256 Verified)

Use the release script `install-novus-agent.sh` (synchronized between `dist/install-novus-agent.sh` and `.github/workflows/release-public.yml`):

```bash
export NOVUS_AGENT_STATE_ENCRYPTION_KEY="$(openssl rand -hex 32)"
export NOVUS_AGENT_GRPC_LISTEN=":9443"
export NOVUS_AGENT_HTTP_LISTEN="127.0.0.1:8080"
export NOVUS_AGENT_SSH_LISTEN=":2022"
export NOVUS_AGENT_PANEL_URL="https://panel.domain.com"
export NOVUS_AGENT_VFS_POLICY_MODE="scoped_runtime"

bash <(curl -fsSL https://github.com/SGC-NOVUS/agent/releases/download/v0.8.1-dev/install-novus-agent.sh)
```

The installer verifies the binary's SHA-256 digest against `checksums.txt`, writes `/etc/novus/novus-agent.env` (`0600`), and installs the hardened `Type=notify` unit below.

## Production Systemd Unit (`Type=notify` + Watchdog)

```ini
[Unit]
Description=NOVUS Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
WatchdogSec=30
EnvironmentFile=-/etc/novus/novus-agent.env
ExecStart=/usr/local/bin/novus-agent daemon
Restart=always
RestartSec=3
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
```

`novus-agent` emits `sd_notify("READY=1")` after listeners bind and sends `WATCHDOG=1` every `WATCHDOG_USEC / 2` (`15s` when `WatchdogSec=30`).

### Optional Resource Profile Drop-In

On hosts bootstrapped by `novus-installer`, `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf` applies cgroup caps based on `NOVUS_AGENT_RESOURCE_PROFILE` in `/etc/novus/novus-agent.env`:

- `tiny`: `MemoryMax=128M`, `CPUQuota=20%`, `TasksMax=1024`
- `standard`: `MemoryMax=256M`, `CPUQuota=40%`, `TasksMax=2048`
- `performance`: `MemoryMax=512M`, `CPUQuota=80%`, `TasksMax=4096`

## Port & Socket Matrix

| Endpoint | Default | Exposure | Notes |
| --- | --- | --- | --- |
| gRPC TLS 1.3 / mTLS | `:9443` | Trusted Panel IP(s) only | Restrict with UFW on remote nodes |
| HTTP / WS / Probes | `127.0.0.1:8080` | Loopback only | Never bind to `0.0.0.0` |
| SFTP-only SSH | `:2022` | Optional / restricted | Disable firewall access if unused |
| Dedicated VFS Upload HTTPS | *(disabled)* | Public HTTPS (or local Nginx TLS) | Requires all 4 `NOVUS_AGENT_UPLOAD_*` vars |
| Unix Socket IPC | `/run/novus/agent.sock` | Localhost (`0660 root:novus-panel`) | Only `agent.ping` / `ping` / `status` |

## Upgrades & `UpdateAgent` Self-Update

1. **Automated (recommended via Panel):** `novus-panel` checks GitHub Releases (`SGC-NOVUS/agent`) and invokes `NovusAgent.UpdateAgent`. `internal/modules/update_manager/application` downloads the matching `linux/{amd64,arm64}` binary, verifies SHA-256 against `checksums.txt`, keeps a `.bak` backup of the previous binary for rollback, replaces `/usr/local/bin/novus-agent`, and triggers `systemctl restart novus-agent`. Non-Linux or non-`amd64`/`arm64` hosts return `unsupported_platform`.
2. **Manual upgrade:** Re-run `install-novus-agent.sh` pinned to the target tag (preserving `/etc/novus/agent.yaml` and `/etc/novus/tls/`) or replace `/usr/local/bin/novus-agent` after verifying `sha256sum -c checksums.txt`, then run `systemctl restart novus-agent`.

## Key Files & Backup Checklist

Back up the following off-host (encrypted):

- `/etc/novus/agent.yaml` and `NOVUS_AGENT_STATE_ENCRYPTION_KEY`
- `/etc/novus/tls/{ca.crt,agent.crt,agent.key}` (and `ca.key` if this host holds the CA)
- `<dirname(state)>/ssh_host_rsa_key` (prevents SSH host-key change warnings for SFTP clients)
- `/etc/novus/secrets/novus-license.token` (if used)
- `/etc/novus/os_lifecycle_policy.json` and `/etc/novus/runtime-vm-quota-policy.json`
- `<dirname(state)>/reinstall-receipts`
