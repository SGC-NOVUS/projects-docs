---
id: operator-runbook-deployment
cluster: novus-os
category: panel-core-panel-core-operators
order: 10
status: active
version: 0.12.1-dev
title: Runbook — Deployment & Services
description: Day-0/Day-1 production runbook for systemd services, Nginx templates,
  PG-only mode, health checks, and safe restarts.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/deployment-and-services.md
managed_by: sync_private_docs
---
# Runbook: Deployment & Services

- **Prerequisites:** Fresh install via `novus-installer` (`v0.2.4-dev`) or manual release extraction from `deploy/release/build_go_release.sh`.
- **Risk:** Low (read-only verification) / Medium (service restart interrupts active WebSocket PTY sessions).

## 1. Service & Socket Inventory

| Service | User | Listen Address | Key Files |
| --- | --- | --- | --- |
| `novus-panel.service` | `novus` | `127.0.0.1:18087` (installer) / `127.0.0.1:18080` (template) | `/etc/novus/secrets/novus-panel.env`, `LoadCredential=master.sealed:...`, `/var/lib/novus-panel` |
| `novus-id.service` | `novus_id` | `127.0.0.1:18086` (loopback mandatory) | `/etc/novus/secrets/novus-id.env`, `/etc/novus/id-go/active.pem`, `ExecStartPre=... --check` |
| `novus-agent.service` | `root` | `127.0.0.1:9443` / `:9443` gRPC, `127.0.0.1:8080` HTTP, `:2022` SFTP | `/etc/novus/novus-agent.env`, `/etc/novus/agent.yaml`, `/etc/novus/tls/` |
| `nginx.service` | `www-data` | `:80`, `:443` | `deploy/templates/novus-panel.nginx.conf`, `novus-id.nginx.conf` |
| `postgresql.service` | `postgres` | `/var/run/postgresql:5432` | `novus_os`, `novus_id`, `novus_sd` |

## 2. Clean PostgreSQL-Only Mode

Customer MariaDB (`PAYLOAD_DB_*`) is **optional**. When deploying without hosted MariaDB customer databases, leave all `PAYLOAD_DB_*` variables unset; `novus-panel` and `novus-id` run solely on PostgreSQL 18.

## 3. Pre-Flight Validation & Safe Restart

```bash
# Validate configs before restart
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel --check
sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
  /usr/local/bin/novus-id --check
sudo nginx -t

# Graceful restart (drains all 14–16 background workers)
sudo systemctl restart novus-id novus-panel
sudo systemctl reload nginx
```

## 4. Verification

```bash
sudo systemctl is-active novus-id novus-panel novus-agent nginx postgresql
curl -sfS -H "Host: panel.domain.com" http://127.0.0.1:18087/api/health
curl -sfS http://127.0.0.1:18086/health
curl -sfS http://127.0.0.1:8080/api/v1/health
curl -s -o /dev/null -w "%{http_code}\n" https://id.domain.com/health  # expect 404
```

## 5. Rollback

If a binary upgrade fails `--check` or `/api/health`, restore the previous `/usr/local/bin/novus-panel` and `/usr/local/bin/novus-id` binaries, verify permissions (`0755`), and run `systemctl restart novus-id novus-panel`.
