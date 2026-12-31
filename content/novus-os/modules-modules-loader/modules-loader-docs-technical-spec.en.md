---
id: module-loader-technical-spec
cluster: novus-os
category: modules-modules-loader
order: 50
status: deferred-v1.1
version: 1.0.0
title: Loader Studio — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module loader.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/technical-spec.md
managed_by: sync_private_docs
---
# Loader Studio — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `loader` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `content` / `is_core=false` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Loader\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /loader`, `icon: download-cloud`, `order: 5`, `label: sidebar.loader`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/loader/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Deferred v1.1 (fail-closed in Go)
- **Go domain(s):** None — intentionally absent in `panel-core` Go runtime
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **0 paths**, **0 operations**

## 3. Declared Permissions

- `platform.loader.read`
- `platform.loader.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (6 files)

- `Routes/api_loader.php`
- `Services/Loader/LoaderProjectService.php`
- `Services/Loader/LoaderShortlinkConfig.php`
- `Services/Loader/LoaderTranscodeService.php`
- `Services/Loader/SftpAccessService.php`
- `Services/Loader/ShortlinkService.php`

### `src/Frontend/` (3 files)

- `Loader/routes.ts`
- `Loader/style.css`
- `Loader/views/LoaderIndex.vue`

### `database/` (0 files)

*(none)*

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

No active Go HTTP routes exist for this module in `panel-core` `0.12.1-dev` (`docs/openapi.yaml` has `paths: {}`).

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Deferred v1.1 — zero active Go routes and zero OpenAPI 3.1 paths (`paths: {}`).
- Legacy PHP files in `src/Backend/` are non-executable reference artifacts.
