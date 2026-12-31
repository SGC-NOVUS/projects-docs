---
id: panel-core-docs-index
cluster: novus-os
category: panel-core-panel-core-general
order: 10
status: active
version: 0.12.1-dev
title: NOVUS-OS Documentation Portal
description: Complete entry point for end users, operators, administrators, SREs,
  developers, and integrators covering NOVUS-OS Panel, NOVUS-ID, Agent, Installer,
  and Modules.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/README.md
managed_by: sync_private_docs
---
# NOVUS-OS Documentation

Welcome to the English Single Source of Truth for **NOVUS-OS `panel-core` (`0.12.1-dev`)**, the Go-based control plane (`novus-panel` + `novus-id`) and its embedded Vue 3.5 / Tailwind CSS 4.3 interface.

All examples use neutral placeholder domains (`panel.domain.com`, `id.domain.com`, `docs.domain.com`, `node1.domain.com`, `admin@domain.com`). Downstream translations (`ru`, `uk`) are generated via `projects-docs` and published via `POST /api/docs`.

> **Compatibility baseline:** `panel-core` `0.12.1-dev` · `agent-core` `v0.8.1-dev` · `installer` `v0.2.4-dev` · Go `1.27` (CI `1.27.5`) · PostgreSQL `18` · Node.js `26` (build-time only).

## Choose Your Path

| Audience | Recommended Starting Point |
| --- | --- |
| **Client / End User (`account` portal & `viewer`)** | [Getting Started](getting-started/README.md) → [User Guide](user/index.md) → [Account & Auth](user/account-and-auth.md) |
| **Operator (`operator`, `server_admin`, `db_manager`)** | [User Guide](user/index.md) → [Roles & Access](user/roles-and-access.md) → [End-to-End Journeys](user/end-to-end-journeys.md) |
| **Administrator (`admin`, `global_admin`, `system_admin`)** | [Administration Guide](user/administration.md) → [Operators & Runbooks](operators/README.md) |
| **SRE / DevOps** | [Architecture](architecture/ARCHITECTURE.md) → [Operators & Runbooks](operators/README.md) → [Reference](reference/index.md) |
| **Developer / API Integrator** | [Quick Start](QUICK_START.md) → [Technical Architecture](technical/README.md) → [API & Auth](api-reference/authentication.md) → [gRPC Contract](api-reference/grpc_agent_contract.md) |
| **Looking up a term, error, port, or FAQ?** | [Knowledge Base A–Z](knowledge-base/index.md) |

## Complete Documentation Map

### Getting Started & Overview
- [Getting Started](getting-started/README.md) — First steps, prerequisites, and post-install checklist
- [Architecture Overview](architecture/ARCHITECTURE.md) — Go control-plane, `novus-id`, `novus-agent`, PostgreSQL 18, and sequence diagrams
- [Ecosystem Manifest](architecture/ECOSYSTEM_MANIFEST.md) — Normative boundaries between `panel-core`, `agent-core`, `installer`, and `modules`
- [Module Specification](architecture/MODULE_SPECIFICATION.md) — Go domains, Vue modules, and plugin contracts

### User Guide (Client → `system_admin`)
- [User Guide Index](user/index.md) — Full overview of the panel UI (`AppShell.vue`, 5 groups, 4 themes, 3 locales)
- [Account, NOVUS•ID & Authentication](user/account-and-auth.md) — Login, Passkeys, TOTP, recovery, sessions, owned OAuth2 apps (`0082`), API keys
- [Roles, Permissions & Access Control](user/roles-and-access.md) — All 7 seeded roles, inheritance, subusers, OIM policies, step-up `423`
- [Overview, Monitoring & IMS](user/overview-monitoring-ims.md) — Dashboard, probes, WAN cycles, alerts, IMS & Service Desk status
- [Infrastructure: Nodes, Docker & Websites](user/infrastructure-workflows.md) — Nodes/pairing/`UpdateAgent`, instances/game servers/PTY, websites/Nginx/SSL
- [Resources: Databases, Files & Backups](user/resources-workflows.md) — PostgreSQL/MariaDB, VFS/Cloud/SFTP, backup plans & Restore Drills
- [System & Administration](user/administration.md) — Users, scheduler, settings (`sso_external`, hot-reload, `enforce_panel_login`), security, terminal, branding
- [End-to-End Journeys](user/end-to-end-journeys.md) — 4 complete walkthroughs from clean VPS to DR drills

### Operations & SRE Runbooks
- [Operators Guide & Runbook Index](operators/README.md) — Modular Day-0/1/2/DR runbooks (deployment, migrations, mTLS, SSO, key rotation, recovery)

### Technical Reference
- [Reference Index](reference/index.md) — Master map of all generated and hand-verified technical references
- [CLI Reference (`novus-panel` & `novus-id`)](reference/cli.md) — All flags and administrative subcommands
- [Environment Variables](reference/environment-variables.md) — Complete Go runtime configuration for `novus-panel` and `novus-id`
- [Background Workers](reference/background-workers.md) — All 14 mandatory + 2 conditional workers
- [PostgreSQL 18 Schema & Migrations](reference/database-migrations.md) — `novus_os`, `novus_id`, `novus_sd`, `0001`–`0082`, `SECURITY DEFINER` functions
- [Frontend, Themes & i18n](reference/frontend-and-i18n.md) — Vue 3.5 stack, `themes.css` vs `themeCatalog.js`, `resources/locales/`, deferred modules
- [Public Nomenclature & ID Sequences](reference/nomenclature.md) — Dual-layer UUIDv7 + monotonic `NID`/`NOD`/`NGP`/`SVC`/`WEB`/`TRX`/`TCK`/`AUD` counters (`0015`–`0018`)
- [Authentication & OIDC Contract](api-reference/authentication.md) — Session, API keys, Passkeys, TOTP, External/Own OIDC, self-service OAuth2 apps
- [gRPC Agent Contract](api-reference/grpc_agent_contract.md) — 5 services, HMAC/mTLS, `NovusFileSystem` status
- [REST API Overview](api-reference/rest_endpoints.md) & [Integration Examples](api-reference/integration_examples.md)
- [OpenAPI 3.1](api-reference/openapi_3.1.yaml) & [AsyncAPI WebSocket](api/asyncapi.ws.yaml)

### Knowledge Base A–Z
- [Knowledge Base Index](knowledge-base/index.md) — Entry point to the complete A–Z Knowledge Base
- [Glossary (A–Z)](knowledge-base/glossary.md) — Every platform term defined with code traceability
- [Consolidated Matrices](knowledge-base/matrices.md) — Ports, paths, systemd units, users, version compatibility, permissions
- [Troubleshooting & Error Code Registry](TROUBLESHOOTING.md) — Real error codes, symptoms, and recovery steps
- [FAQ](knowledge-base/faq.md) — Role-organized frequently asked questions
- [Known Limitations & Feature Status](knowledge-base/known-limitations.md) — Honest register of deferred, stubbed, and transitional items

### Security, Developers & Legal
- [Hardening Guide](security/hardening_guide.md) & [Data Protection](security/db_id_data_protection.md)
- [Technical Architecture](technical/README.md), [Quick Start](QUICK_START.md), [Contributing](CONTRIBUTING.md)
- [ADRs](adr/README.md) & `legal/` (notice: `legal/*.md` are currently stub placeholders awaiting legal review)

> **Private internal documentation:** Dated audits, Phase 2/3 Go migration evidence, cutover packets, and R5 test logs live under `docs/dev/` and `docs/dev/archive/` and are excluded from public export.
