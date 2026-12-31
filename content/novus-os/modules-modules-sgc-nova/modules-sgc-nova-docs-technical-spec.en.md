---
id: module-sgc-nova-technical-spec
cluster: novus-os
category: modules-modules-sgc-nova
order: 50
status: transitional
version: 1.1.1
title: SGC N.O.V.A Assistant — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module sgc-nova.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/technical-spec.md
managed_by: sync_private_docs
---
# SGC N.O.V.A Assistant — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `sgc-nova` |
| **Version (`module.json` on disk)** | `1.1.1` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `ai` / `is_core=false` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\SgcNova\Providers\SgcNovaServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Widget (`id: sgc-nova-assistant`, `icon: sparkles`) |
| **Dependencies** | `novus-id` (>=1.0.0) |
| **Release Artifacts (`releases/sgc-nova/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.0.1` (NO-tar.gz, sig.json); `1.1.1` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Transitional (Active Go HTTPS proxy · legacy PHP shims broken)
- **Go domain(s):** `internal/domains/runtime/delivery/http/phase13_handlers.go` (2 routes: `POST /api/v1/ai/nova/chat`, `POST /api/v1/ai/nova/gateway/chat`)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **2 paths**, **2 operations**

## 3. Declared Permissions

- `ai:chat:invoke`
- `docs:catalog:read`

## 4. Verified Source File Inventory

### `src/Backend/` (16 files)

- `Config/copilot.php`
- `Config/nova.php`
- `Modules/Copilot/Http/controllers.php`
- `Modules/Copilot/Http/Controllers/AssistantController.php`
- `Modules/Copilot/Providers/copilot_core.php`
- `Modules/Copilot/Routes/api.php`
- `Modules/Copilot/Services/AzureAssistantService.php`
- `Modules/Copilot/Services/NovaRuntimeSecretsService.php`
- `Modules/Copilot/Services/runtime_services.php`
- `Modules/Nova/Http/controllers.php`
- `Modules/Nova/Http/Controllers/AssistantController.php`
- `Modules/Nova/Providers/nova_core.php`
- `Modules/Nova/Routes/api.php`
- `Modules/Nova/Services/AzureAssistantService.php`
- `Modules/Nova/Services/NovaRuntimeSecretsService.php`
- `Modules/Nova/Services/runtime_services.php`

### `src/Frontend/` (2 files)

- `Copilot/components/NovaWidget.vue`
- `Nova/components/NovaWidget.vue`

### `database/` (0 files)

*(none)*

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/v1/ai/nova/chat` | POST /api/v1/ai/nova/chat |
| `POST` | `/api/v1/ai/nova/gateway/chat` | POST /api/v1/ai/nova/gateway/chat |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Transitional state: 3 broken self-require PHP shims in `src/Backend/Modules/Nova/`, duplicated `NovaWidget.vue` (`Copilot/` vs `Nova/`).
- Version drift: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`), and `releases/sgc-nova/1.1.1/` (signed `.sig.json` present; orphan `1.0.1/` removed).
- Permissions use colon syntax (`ai:chat:invoke`, `docs:catalog:read`).
