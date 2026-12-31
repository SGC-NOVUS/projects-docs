---
id: module-security-architecture
cluster: novus-os
category: modules-modules-security
order: 30
status: active
version: 1.0.0
title: Security Hub, Auth, Firewall & Master Key — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module security.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/architecture.md
managed_by: sync_private_docs
---
# Security Hub, Auth, Firewall & Master Key — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/security` (23 Go files; 19 `/api/security/*` + 34 `/api/auth/*` + `GET /api/client/account`)
- **Legacy PHP plugin manifest (`modules/security/module.json`):** declares provider `Novus\Modules\Security\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /security`, `icon: shield-check`, `order: 14`, `label: sidebar.security`)
- **Dependencies:** None

## Runtime Design Notes

- Firewall and Fail2Ban operations delegate to `novus-agent` via signed `ExecuteWebsiteIntent` RPCs (`firewall.*`, `fail2ban.*`).
- Control-plane master key uses `NOVUS_HYBRID_AUTO_UNSEAL_V1` (`/etc/novus/secrets/master.sealed`, `0640 root:novus`), delivered via systemd `LoadCredential=` and bound to `SHA-256(machine_id + primary_mac)`.
- Browser authentication sets `__Host-novus-session` (`HttpOnly`, `Secure`) with dummy-hash timing guard on password checks.
- Sensible actions enforce HTTP `423 step_up_required` requiring fresh TOTP verification.
- `modules/security/docs/legacy/` retains two historical Russian implementation docs (excluded from `projects-docs` sync).

## Environment Variables Affecting This Module

- `NOVUS_MASTER_KEY_HYBRID_SEALED_PATH`
- `NOVUS_PANEL_JWT_SECRET`
- `NOVUS_SSO_ISSUER`
- `NOVUS_SSO_ONLY`
- `NOVUS_LICENSE_ENFORCEMENT`

## Source Tree Footprint (`modules/security/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 29 | Legacy PHP reference implementation |
| `src/Frontend/` | 3 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- `modules/security/docs/legacy/` contains two historical Russian Markdown files (excluded from public export by `projects-docs`).
- TPM2 sealing (`tier3_tpm2_hardware_sealing`) referenced in legacy PHP classes is **not implemented** in `novus-installer` Go bootstrap.
