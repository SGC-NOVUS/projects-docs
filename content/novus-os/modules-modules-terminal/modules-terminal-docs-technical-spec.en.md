---
id: module-terminal-technical-spec
cluster: novus-os
category: modules-modules-terminal
order: 50
status: active
version: 1.0.0
title: Terminal PTY & Log Viewer — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module terminal.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/technical-spec.md
managed_by: sync_private_docs
---
# Terminal PTY & Log Viewer — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `terminal` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `core` / `is_core=true` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Terminal\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /terminal`, `icon: terminal`, `order: 15`, `label: sidebar.terminal`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/terminal/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane)
- **Go domain(s):** `internal/domains/terminal` (8 Go files, 2 mux routes incl. WS) + `internal/domains/runtime` (3 `/api/terminal/*` routes)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **4 paths**, **4 operations**

## 3. Declared Permissions

- `platform.terminal.connect`

## 4. Verified Source File Inventory

### `src/Backend/` (3 files)

- `Controllers/TerminalController.php`
- `Routes/api_terminal.php`
- `Services/Terminal/LogViewerService.php`

### `src/Frontend/` (3 files)

- `Terminal/routes.ts`
- `Terminal/style.css`
- `Terminal/views/TerminalIndex.vue`

### `database/` (0 files)

*(none)*

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/instances/{nid}/pty-ticket` | Issue a single-use container console ticket |
| `GET` | `/api/terminal/files` | GET /api/terminal/files |
| `GET` | `/api/terminal/since` | GET /api/terminal/since |
| `GET` | `/api/terminal/tail` | GET /api/terminal/tail |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- WebSocket endpoint `GET /ws/instances/{nid}/pty` is documented in `panel-core/docs/api/asyncapi.ws.yaml` rather than REST `openapi_3.1.yaml`.
