---
id: panel-core-module-specification
cluster: novus-os
category: panel-core-panel-core-architecture
order: 20
status: active
version: 0.12.1-dev
title: Module & Domain Specification
description: How NOVUS-OS organizes Go backend domains, Vue 3.5 feature modules, deferred
  v1.1 modules, and external SGC-NOVUS/modules plugin contracts.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/architecture/MODULE_SPECIFICATION.md
managed_by: sync_private_docs
---
# Module & Domain Specification

NOVUS-OS organizes functionality across two aligned layers:

1. **Built-in Go control plane (`panel-core`):** 24 Go domains under `core-go/internal/domains/` and 24 Vue module directories under `resources/js/modules/`.
2. **External plugin/registry repository (`SGC-NOVUS/modules`):** declarative manifests (`module.json`), release archives, signatures, documentation, locales, and `contracts/panel-agent-api.manifest.json`.

## Active Navigation & Module Mapping (`AppShell.vue`)

| Sidebar Group | Route Slug | URL Path | Vue Module (`resources/js/modules/`) | Owning Go Domain (`core-go/internal/domains/`) |
| --- | --- | --- | --- | --- |
| `overview` | `dashboard` | `/` | `Overview` | `dashboard`, `runtime` |
| `overview` | `ims` | `/service-desk` | `Ims` / `ServiceDesk` | `ims`, `runtime` |
| `overview` | `monitoring` | `/monitoring` | `Monitoring` | `monitoring`, `runtime` |
| `infrastructure` | `agents` | `/nodes` | `Nodes` / `Agents` | `agents`, `transport`, `runtime` |
| `infrastructure` | `dockers` | `/dockers/servers`, `/dockers/services` | `Services` | `instances`, `runtime` |
| `infrastructure` | `websites` | `/network` | `Websites` | `runtime`, `networkchannels` |
| `resources` | `databases` | `/databases` | `Databases` | `databases` |
| `resources` | `files` | `/files` | `Files` | `runtime` |
| `resources` | `backups` | `/backups` | `Backups` | `backups`, `runtime` |
| `system` | `users` | `/users` | `Users` | `users`, `iam` |
| `system` | `scheduler` | `/scheduler` | `Scheduler` | `scheduler` |
| `administration` | `settings` | `/settings` | `Settings`, `NovusId` | `settings`, `novusidadmin`, `branding` |
| `administration` | `security` | `/security` | `Security` | `security`, `iam` |
| `administration` | `terminal` | `/terminal` | `Terminal` | `terminal`, `runtime` |
| *(user menu)* | `profile` | `/profile` | `Profile` | `profile`, `security` |

## Deferred & Non-Navigation Modules

| Module | Status in `panel-core` (`0.12.1-dev`) | Notes |
| --- | --- | --- |
| `Bots` (`/services/bots`) | **Deferred v1.1** | Omitted from `NAV_GROUPS`; `/api/bots/telegram/*` blocked in `audit-go-openapi` |
| `Loader` (`/network/loader-studio`) | **Deferred v1.1** | Omitted from `NAV_GROUPS`; `/api/loader/*` blocked in `audit-go-openapi` |
| `Matrices` (`/matrices`) | **Deferred v1.1** | Omitted from `NAV_GROUPS`; `/api/matrices*` blocked in `audit-go-openapi` |
| `Oim` | CSS/backend only | `resources/js/modules/Oim/` contains `style.css` only; policy API lives in `iam` |
| `Setup` | CSS only | Initial install handled by `novus-installer` |
| `Nova` | Widget | `NovaWidget.vue` integration widget |

## Plugin Manifest Contract (`SGC-NOVUS/modules`)

External modules declare:

- `slug`, `version` (SemVer), `category`, `is_core`, `installable_in_setup`
- `platform_contract`: `panel-agent-api@1.0.0`
- `runtime.panel.mode`: `plugin` (replacing deprecated `source-overlay`)
- `permissions`: flat capability strings (most modules use `platform.<module>.read/.manage`; `novus-id` uses `auth:*`; `sgc-nova` uses `ai:*` / `docs:*`)
- `slots.sidebar.order`: unique integer ordering (note: `ims` and `monitoring` currently collide on `2`)
- Signed release archive (`.tar.gz`, `.sha256`, `.sig.json`) indexed in `registry/index.json`

Module release integrity is verified using `/etc/novus/secrets/module_registry_public_keys.json` (key ID `sgc-novus-modules`).
