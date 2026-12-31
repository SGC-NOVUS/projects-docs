---
id: agent-core-docs-index
cluster: novus-os
category: agent-core-agent-core-general
order: 10
status: active
version: 0.8.1-dev
title: NOVUS Agent-Core Documentation
description: Index of operator, administrator, security, reference, and developer
  documentation for novus-agent v0.8.1-dev.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/README.md
managed_by: sync_private_docs
---
# NOVUS Agent-Core Documentation

**Version:** `0.8.1-dev` · **Branch:** `GO` · **Go directive:** `1.26.0` (release CI builds with Go `1.27.5`)

This directory is the English Single Source of Truth for `novus-agent`, the NOVUS-OS data-plane daemon. All examples use neutral placeholder domains (`panel.domain.com`, `node1.domain.com`, `id.domain.com`).

## Start by Role

| Role | Recommended Reading Path |
| --- | --- |
| **Node / System Administrator** | [Getting Started](getting-started/README.md) → [Deployment](DEPLOYMENT.md) → [Pairing](PAIRING.md) → [Configuration](CONFIGURATION.md) → [Troubleshooting](TROUBLESHOOTING.md) |
| **Panel Operator** | [Capabilities Matrix](CAPABILITIES_MATRIX.md) → [VFS](VFS.md) → [Nginx & Network](NGINX_AND_NETWORK.md) → [Network Guest Remediation Runbook](NETWORK_GUEST_REMEDIATION_RUNBOOK.md) |
| **Security Reviewer** | [Security](SECURITY.md) → [Pairing](PAIRING.md) → [VFS](VFS.md) → [ADRs](adr/README.md) |
| **Module / Integration Developer** | [Architecture](ARCHITECTURE.md) → [API & Transport](API.md) → [gRPC RPC & Intent Reference](REFERENCE_RPC_AND_INTENTS.md) |

## Document Inventory

### Public Guides & References

- **[Getting Started](getting-started/README.md)** — Fast path from Linux host to paired `novus-agent`.
- **[Architecture](ARCHITECTURE.md)** — Binaries, CLI commands, 8 `internal/modules/*`, `pkg/*`, transport listeners, systemd `sd_notify`.
- **[Configuration Reference](CONFIGURATION.md)** — Complete environment variable reference across `config.go`, `runtime_surface`, `license.go`, ACME, `cloudvfs`, and `novus-grpc-probe`, plus JSON policy files and deprecated aliases.
- **[gRPC RPC & Signed Intent Reference](REFERENCE_RPC_AND_INTENTS.md)** — Source-extracted table of all 5 gRPC services (143 RPCs) and signed `ExecuteWebsiteIntent` methods.
- **[API & Transport Contract](API.md)** — Authentication/HMAC signing rules, metadata headers, WebSocket console, HTTP runtime probes, HTTPS VFS upload, Unix IPC, SFTP, `panel_command_worker`, and error codes.
- **[Capabilities & Defaults Matrix](CAPABILITIES_MATRIX.md)** — Exact default state of every feature flag, preview-only operation, and unimplemented stub.
- **[Deployment & Upgrades](DEPLOYMENT.md)** — Checksum-verified installation, systemd `Type=notify`/`WatchdogSec=30` unit, resource profiles, ports, prerequisites, backups, and `UpdateAgent` rollback.
- **[Pairing](PAIRING.md)** — Token generation, read-only status checks, encrypted `agent.yaml`, secret rotation, and node unclaim.
- **[VFS & Container Filesystem](VFS.md)** — `scoped_runtime` vs `host_admin`, symlink protection, upload/extraction limits, dedicated HTTPS stream upload.
- **[Nginx & Network Management](NGINX_AND_NETWORK.md)** — 24 presets, 4 templates, conflict guard (`conflicts.go`), PHP-FPM watchdog, ACME auto-renew, and WAN traffic cycles.
- **[Security](SECURITY.md)** — TLS 1.3 / mTLS, HMAC-SHA256, replay guard, rate limiting, audit logging, license enforcement, and SFTP restrictions.
- **[Troubleshooting](TROUBLESHOOTING.md)** — `novus-grpc-probe`, log triage, and fixes for common runtime failures.
- **[Network Guest Remediation Runbook](NETWORK_GUEST_REMEDIATION_RUNBOOK.md)** — Preview-only guest network remediation workflow.

### Architecture Decision Records

- **[ADR Index](adr/README.md)** — Key architectural decisions (`0001`–`0003`).

### Commercial / Overview Sheets

- **[Agent Footprint One-Pager](AGENT_FOOTPRINT_ONE_PAGER.md)** — Resource footprint overview.
- **[Hosting Provider Pitch Block](HOSTING_PROVIDER_PITCH_BLOCK.md)** — Summary block for hosting partners.

### Internal Engineering Records (Excluded from Public Export)

Team-only audits, historical plans, and snapshots live in `docs/dev/` (indexed in `docs/dev/README.md`) and are excluded from `projects-docs` publication.
