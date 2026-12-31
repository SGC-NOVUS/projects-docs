---
id: knowledge-base-matrices
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 20
status: active
version: 0.12.1-dev
title: Consolidated Ecosystem Matrices
description: Single-page reference matrices for version compatibility, ports and UFW,
  filesystem layout, systemd units, users, resource profiles, and CLI commands across
  all NOVUS-OS repos.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/matrices.md
managed_by: sync_private_docs
---
# Consolidated Ecosystem Matrices

## 1. Compatibility Baseline Matrix

| Component | Repository / Branch | Version | Go Toolchain | Active Role |
| --- | --- | --- | --- | --- |
| **`panel-core`** | `SGC-NOVUS/panel-core` (`GO`) | `0.12.1-dev` | `1.27` (`go.mod`) / `1.27.5` (CI) | Control-plane (`novus-panel`, `novus-id`) |
| **`agent-core`** | `SGC-NOVUS/agent-core` (`GO`) | `v0.8.1-dev` | `1.26.0` (`go.mod`) / `1.27.5` (CI) | Data-plane (`novus-agent`, `novus-grpc-probe`) |
| **`installer`** | `SGC-NOVUS/installer` (`main`) | `v0.2.4-dev` | `1.26.0` (`go.mod`) / `1.27.5` (CI) | Ephemeral bootstrapper (`novus-installer`) |
| **`modules`** | `SGC-NOVUS/modules` (`main`) | `1.0.0` (registry) | — | 20 module manifests, contracts, registry |

## 2. Port & Firewall Matrix

| Port / Proto | Process | Default Bind | Exposure | Notes |
| --- | --- | --- | --- | --- |
| `22/tcp` | `sshd` | host | Public / restricted | Administration SSH |
| `80/tcp` | `nginx` | `0.0.0.0:80` | Public | HTTP redirect + ACME HTTP-01 |
| `443/tcp` | `nginx` | `0.0.0.0:443` | Public | HTTPS TLS 1.2/1.3 reverse proxy |
| `2022/tcp` | `novus-agent` | `:2022` | Optional / restricted | SFTP-only listener (no shell/exec) |
| `5432/tcp` | `postgresql` | socket / loopback | Localhost | Control-plane DBs (`novus_os`, `novus_id`, `novus_sd`) |
| `3306/tcp` | `mariadb` *(optional)* | localhost | Localhost | Customer databases (`PAYLOAD_DB_*`) |
| `8080/tcp` | `novus-installer` *(temp)* | `--listen` (`:8080`) | **Use SSH tunnel** | Not opened by UFW; self-removes on completion |
| `8080/tcp` | `novus-agent` | `127.0.0.1:8080` | Loopback only | `/api/v1/health`, WS console, signed probes |
| `9443/tcp` | `novus-agent` | `127.0.0.1:9443` / `:9443` | Trusted Panel IPs | gRPC TLS 1.3 / mTLS (UFW `ALLOW` added by installer) |
| `18086/tcp` | `novus-id` | `127.0.0.1:18086` | Loopback mandatory | Behind Nginx `id.domain.com` (`/health` → `404`) |
| `18087/tcp` | `novus-panel` | `127.0.0.1:18087` (installer) / `:18080` (template) / `:8081` (dev) | Loopback only | Behind Nginx `panel.domain.com` |

## 3. Canonical Filesystem & Ownership Matrix

| Path | Mode / Owner | Component | Contents |
| --- | --- | --- | --- |
| `/usr/local/bin/novus-{panel,id,agent}` | `0755 root:root` | All | Go runtime binaries |
| `/opt/novus-deploy/{deploy,database}` | `0755` | `panel-core` | Migration script & SQL files |
| `/var/lib/novus-panel/` | `0700 novus:novus` | `novus-panel` | `WorkingDirectory` / `StateDirectory` |
| `/var/lib/novus/volumes/{games,service,web}` | `0755` | `novus-agent` | Persistent instance volumes |
| `/www/containers` | symlink → `volumes/web` | `novus-agent` | Navigation alias only |
| `/www/sites/` | `0755` | `novus-agent` | Classic host-level websites |
| `/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS` | managed | `novus-agent` | Local cloud-VFS backup vault |
| `/etc/novus/secrets/` | `0750 root:novus` | Control plane | Secrets directory (outside web roots) |
| `/etc/novus/secrets/novus-panel.env` | `0640 root:novus` | `novus-panel` | Panel env vars |
| `/etc/novus/secrets/novus-id.env` | `0640 root:novus_id` | `novus-id` | IdP env vars |
| `/etc/novus/secrets/master.sealed` | `0640 root:novus` | `novus-panel` | Sealed 32-byte master key (`NOVUS_HYBRID_AUTO_UNSEAL_V1`) |
| `/etc/novus/secrets/module_registry_public_keys.json` | `0640 root:novus` | `novus-panel` | Module signature verification keys |
| `/etc/novus/panel-go/node.kek` | `0600 novus:novus` | `novus-panel` | Node credential KEK |
| `/etc/novus/id-go/active.pem` | `0600 novus_id:novus_id` | `novus-id` | RSA-2048 OIDC signing key |
| `/etc/novus/tls/` | keys `0600` | Panel + Agent | ECDSA P-256 internal CA + leaf certs |
| `/etc/novus/agent.yaml` | `0600` | `novus-agent` | Encrypted pairing state |
| `/etc/novus/novus-agent.env` | `0600` | `novus-agent` | Agent env vars |
| `/etc/novus/manifest.json` | `0600` | `installer` | Bootstrap manifest (`schema_version: 1.1`) |
| `/etc/novus/installer-audit.log` | `0600` | `installer` | JSON-lines install log (no rotation) |
| `/run/novus/agent.sock` | `0660 root:novus-panel` | `novus-agent` | Unix IPC (`agent.ping`, `ping`, `status`) |

## 4. Systemd Units & Resource Profiles

| Unit | User | Type | Special Directives |
| --- | --- | --- | --- |
| `novus-panel.service` | `novus` | `simple` | `LoadCredential=master.sealed:...`, `ProtectSystem=strict`, `NoNewPrivileges`, `ExecStart=/usr/local/bin/novus-panel --production` |
| `novus-id.service` | `novus_id` | `simple` | `ExecStartPre=/usr/local/bin/novus-id --check`, empty `CapabilityBoundingSet` |
| `novus-agent.service` | `root` | `notify` | `WatchdogSec=30`, `LimitNOFILE=1048576`, `ExecStart=/usr/local/bin/novus-agent daemon` |

`novus-agent` systemd drop-in profiles (`20-resource-profile.conf`):

| Profile | `MemoryMax` | `CPUQuota` | `TasksMax` |
| --- | --- | --- | --- |
| `tiny` | `128M` | `20%` | `1024` |
| `standard` *(default)* | `256M` | `40%` | `2048` |
| `performance` | `512M` | `80%` | `4096` |

## 5. CLI Quick Matrix

| Binary | Primary Subcommands / Flags |
| --- | --- |
| `novus-installer` | `--listen`, `--dev`, `--dry-run`, `--version` |
| `novus-agent` | `daemon` (default), `generate-pairing-token --ttl-minutes`, `pairing-status`, `version` |
| `novus-grpc-probe` | `-endpoint`, `-panel-uuid`, `-master-secret`, `-node-uuid`, `-mode`, `-timeout`, `-insecure`, `-tls-*` |
| `novus-panel` | `--production`, `--check`, `--check-production-config`, `--version`, `bootstrap-passkey`, `audit-oim-cutover`, `audit-node-credentials`, `seal-node-grpc-secrets --apply`, `seal-node-legacy-keys --apply`, `restore-node-legacy-keys --apply`, `rotate-master-key`, `branding-seed`, `seed-ref-options` |
| `novus-id` | `--check`, `audit-legacy-cutover`, `import-panel-totp [--apply]`, `recover-panel-password <nid>`, `set-legacy-password <nid>`, `client-register <id> <uri>`, `client-rotate <id> <uri>` |
