---
id: knowledge-base-known-limitations
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 40
status: active
version: 0.12.1-dev
title: Known Limitations & Feature Status
description: Verified cross-project register of deferred v1.1 modules, stubs, UI/backend
  gaps, disabled-by-default flags, registry staleness, and engineering debt across
  all 5 NOVUS-OS repositories.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/known-limitations.md
managed_by: sync_private_docs
---
# Known Limitations & Feature Status

Per ADR 0004 (Ground-Truth Documentation), this register records every deferred feature, stub, UI gap, disabled-by-default flag, stale artifact, and verified cross-repo discrepancy as of `2026-12-31`.

## 1. Deferred, Stubbed & Partial Modules

| Repo | Component / Path | Status | Exact Verified Behavior |
| --- | --- | --- | --- |
| `panel-core` | `Bots` (`/services/bots`, `/api/bots/telegram/*`) | **Deferred v1.1** | Stripped from embedded Go build (`__NOVUS_INCLUDE_V11_MODULES__ = false`), blocked in `audit-go-openapi -strict`, 0 OpenAPI paths |
| `panel-core` | `Loader Studio` (`/network/loader-studio`, `/api/loader/*`, `/api/agent/loader/transcode/report`) | **Deferred v1.1** | Stripped from embedded Go build, blocked in `audit-go-openapi -strict`, 0 OpenAPI paths |
| `panel-core` | `Matrices Editor` (`/matrices`, `/api/matrices*`) | **Deferred v1.1** | UI/API deferred and blocked in `audit-go-openapi -strict`; agent signed gRPC intent **`matrix.deploy`** remains active |
| `panel-core` | Standalone `/terminal` (`TerminalIndex.vue`) | **Log viewer only** | `buildSocketUrl()` returns `null` (`pty_instance_required`). Live interactive PTY shells run inside `/dockers/servers/:id` → **Console** (`InstanceConsole.vue`) |
| `panel-core` | `allowedPanelModules` (`security/delivery/http/handlers.go`) | **Fixed** | `terminal` now maps to `platform.terminal.access` and `instance.console`, matching `allowedIdentityModules` |
| `panel-core` | `db_manager` role (`0014`, `0042`) | **Zero direct grants** | Seeded with `viewer` inheritance only — admins must grant `platform.database.manage` / `backup.{export,restore}` explicitly |
| `panel-core` | `platform.registry.{read,admin}` (`0029`) | **Zero direct grants** | Seeded without `role_permissions` rows — must be granted explicitly |
| `panel-core` | `novus-id` root redirect `GET /` | **Hardcoded default** | Redirects to `NOVUS_ID_PUBLIC_SITE` (default points to a project origin if unset) — override in `/etc/novus/secrets/novus-id.env` |
| `modules` | `service-desk` plugin | **Stub** | 0 frontend files, 0 controllers, 0 routes; Panel uses built-in Go `ims` domain (plus `POST /api/ims/service-desk/archive`) |
| `modules` | `oim-iam` plugin | **Backend-only in `modules`** | `src/Frontend/Oim/style.css` is a 49-byte comment stub; `src/Backend/Modules/SecurityIAM/` duplicates 85+ non-IAM routes; live UI lives in `panel-core` Users/Security |
| `modules` | `sgc-nova` plugin | **Transitional** | Go proxies `/api/v1/ai/nova/{chat,gateway/chat}` (fail-closed `503 nova_not_configured`, no SSE). Legacy `Modules/Nova/` has **3 broken self-require PHP shims**; `NovaWidget.vue` duplicated across `Copilot/` & `Nova/`; `/api/v1/copilot/chat` absent |
| `agent-core` | `NovusFileSystem` gRPC service | **1/6 RPCs implemented** | Registered and advertised in health, but only `ReadFileStream` works; remaining 5 RPCs return `Unimplemented` — use `NovusRuntimeSurface.Vfs*` |
| `agent-core` | `NetworkRemediate*` RPCs | **Preview-only** | Follow `agent-core/docs/NETWORK_GUEST_REMEDIATION_RUNBOOK.md` |
| `agent-core` | SSH listener (`:2022`) | **SFTP-only** | Interactive SSH shell and `exec` are not dispatched |
| `installer` | Step 16 (Restore, Integrations, Security Entrance, Cloudflare KMS) | **Unavailable in Go mode** | Calls removed PHP helper (`legacy_php_bootstrap_removed`) |
| `installer` | TPM2 hardware sealing (`tier3_tpm2_hardware_sealing`) | **Not implemented** | No TPM2 sealing logic exists |
| `installer` | Unattended / headless / uninstall / upgrade CLI | **Not implemented** | Interactive web wizard only (`--listen`, `--dev`, `--dry-run`, `--version`) |

## 2. Disabled by Default

| Component | Variable(s) | Default | Effect |
| --- | --- | --- | --- |
| `agent-core` | 8 × `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` | `false` | Cross-node transfer stages disabled |
| `panel-core` | `NOVUS_INSTANCE_TRANSFER_*_ENABLED` | `false` | Transfer preparation/activation/bridge/return disabled |
| `panel-core` / `agent-core` | `NOVUS_LICENSE_ENFORCEMENT` | `off` | Ed25519 license validation disabled |
| `agent-core` | `NOVUS_AGENT_UPLOAD_*` (4 vars) | unset | Dedicated HTTPS VFS streaming upload disabled unless all 4 vars are set |
| `panel-core` | `NOVUS_NETWORK_CYCLE_AGENT_IDS` | empty | `runNetworkCycles` WAN billing worker disabled |
| `novus-id` | `NOVUS_ID_REGISTRATION_ENABLED` | `false` | `/register` self-signup disabled |
| `panel-core` | `ai.nova_endpoint` / `ai.nova_api_key` | unset | `/api/v1/ai/nova/*` returns `503 nova_not_configured` |

## 3. Verified Cross-Repo Engineering & Packaging Debt

- **Theme identifier mismatch (CSS aliased):** `themeCatalog.js`, `ThemeEngine.js`, `branding/application/service.go`, and migration `0003` store `neon_blue` / `midnight`, while `resources/css/themes.css` now defines aliases for both `neon-blue`/`neon_blue` and `nebula`/`midnight` (dark & light) to prevent visual mismatches without breaking existing databases or i18n keys. Canonicalizing DB/i18n IDs remains optional future cleanup.
- **Panel HTTP port default mismatch:** `config.go` (`:8081`), `deploy/templates/novus-panel.production.env.example` (`127.0.0.1:18080`), and `novus-installer` (`127.0.0.1:18087`).
- **Module registry staleness (`modules/registry/index.json`, `2026-11-07`):**
  - Lists `version: "1.0.0"` for all 20 modules (disk has `backups`/`files`/`novus-id`/`settings` `1.1.0`, `sgc-nova` `1.1.1`, `services`/`websites` `1.2.0`).
  - Stale `slots.sidebar.order`: `ims` (`2` in registry vs `1` on disk, colliding with `monitoring: 2`), `service-desk` (`1` vs `17`).
  - Stale `install_requirements` for `websites` (`["nginx", "certbot", "php-fpm"]` vs `["nginx", "php-fpm"]`).
  - Missing `.sig.json` on `1.1.0`/`1.2.0` archives for `backups`, `files`, `novus-id`, `settings`, and `websites` (requires CI `package-module.yml` with `MODULE_SIGNING_PRIVATE_KEY` followed by `build-registry.yml`; orphan `releases/sgc-nova/1.0.1/` was removed).
  - Legacy `"php": ">=8.5"` metadata remains across all 20 `module.json` files.
  - `modules/overview` version drift (`1.0.0` manifest vs `1.1.0` root changelog vs `1.1.1` module changelog); `modules/services` has duplicate nested `components/components/`; `modules/novus-id` has nested `0.1.0` manifest and duplicate Vue components.
- **Installer hardening debt:** `novus-installer` does not verify SHA-256 checksums for downloaded `novus-panel` / `novus-agent` binaries, serves plain HTTP with cookie lacking `Secure`, checks only ports `80`/`443` in preflight, and loads Vue/xterm from public CDNs.
- **Residual PHP tooling & legal stubs:** `panel-core` root retains unused `composer.json`/`artisan`/`phpstan.neon`/`phpunit.xml`, legacy `tools/quality/run_fast_gates.sh`, `tools/audit/services_inventory.php`, and stub Russian `docs/legal/*` files awaiting legal review and multilingual publication.
- **Migration prefix duplicate:** Two idempotent files share prefix `0024_` in `database/migrations_pg/` (`0024_novus_os_vfs_upload_sessions_pg18.sql`, `0024_panel_backup_artifacts_pg18.sql`).
