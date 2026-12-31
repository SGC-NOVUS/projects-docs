---
id: module-settings-technical-spec
cluster: novus-os
category: modules-modules-settings
order: 50
status: active
version: 1.1.0
title: Platform Settings, Branding, Nomenclature & Integrations — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module settings.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/technical-spec.md
managed_by: sync_private_docs
---
# Platform Settings, Branding, Nomenclature & Integrations — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `settings` |
| **Version (`module.json` on disk)** | `1.1.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `core` / `is_core=true` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\Settings\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /settings`, `icon: settings`, `order: 12`, `label: sidebar.settings`) |
| **Dependencies** | None |
| **Release Artifacts (`releases/settings/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, NO-sig) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Active (Go control-plane · `matrices` deferred v1.1)
- **Go domain(s):** `internal/domains/settings` (7 routes) + `branding` (7 routes) + `nomenclature` (11 routes) + `runtime` (`/api/integrations/*`, `/api/ref-options`, `/api/webhooks*`)
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **40 paths**, **40 operations**

## 3. Declared Permissions

- `platform.settings.read`
- `platform.settings.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (12 files)

- `Controllers/IntegrationsController.php`
- `Controllers/NomenclatureController.php`
- `Controllers/SettingsController.php`
- `Routes/api_settings.php`
- `Services/Branding/BrandingService.php`
- `Services/Notifications/DiscordNotifier.php`
- `Services/Notifications/DiscordService.php`
- `Services/Notifications/MailService.php`
- `Services/Notifications/OperatorAlertSink.php`
- `Services/Notifications/TelegramNotifier.php`
- `Services/Notifications/TelegramService.php`
- `Services/Settings/SettingsService.php`

### `src/Frontend/` (16 files)

- `Settings/routes.ts`
- `Settings/style.css`
- `Settings/components/SettingsAppearanceTab.vue`
- `Settings/components/SettingsCoreTab.vue`
- `Settings/components/SettingsIntegrationsTab.vue`
- `Settings/components/SettingsNodesTab.vue`
- `Settings/components/SettingsNomenclatureTab.vue`
- `Settings/components/SettingsNotificationsTab.vue`
- `Settings/components/SettingsResourcePoolsTab.vue`
- `Settings/components/SettingsSecurityTab.vue`
- `Settings/components/SettingsSsoTab.vue`
- `Settings/components/SettingsSteamKeysTab.vue`
- `Settings/components/SettingsUsersTab.vue`
- `Settings/components/settingsPanelContext.js`
- `Settings/views/SettingsIndex.vue`
- `Settings/views/SettingsPanelFeatureModule.vue`

### `database/` (5 files)

- `migrations/0015_nomenclature_shared_counters_pg18.sql`
- `migrations/0016_nomenclature_i18n_and_format_pg18.sql`
- `migrations/0017_nomenclature_seed_en_uk_i18n_pg18.sql`
- `migrations/0018_nomenclature_strip_prefix_suffix_in_names_pg18.sql`
- `migrations/0019_panel_integrations_ssot_pg18.sql`

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

| Method(s) | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/branding` | GET /api/branding |
| `POST` | `/api/branding/clear` | POST /api/branding/clear |
| `POST` | `/api/branding/panel-name` | POST /api/branding/panel-name |
| `POST` | `/api/branding/theme` | POST /api/branding/theme |
| `POST` | `/api/branding/title-template` | POST /api/branding/title-template |
| `POST` | `/api/branding/upload` | POST /api/branding/upload |
| `GET` | `/api/instances/next-id` | GET /api/instances/next-id |
| `GET` | `/api/integrations/cards` | GET /api/integrations/cards |
| `GET` | `/api/integrations/health` | GET /api/integrations/health |
| `GET` | `/api/integrations/master-key` | GET /api/integrations/master-key |
| `POST` | `/api/integrations/master-key/ack` | POST /api/integrations/master-key/ack |
| `GET` | `/api/integrations/modules/registry/status` | GET /api/integrations/modules/registry/status |
| `POST` | `/api/integrations/modules/registry/sync` | POST /api/integrations/modules/registry/sync |
| `POST` | `/api/integrations/save` | POST /api/integrations/save |
| `POST` | `/api/integrations/test` | POST /api/integrations/test |
| `GET` | `/api/nomenclature` | GET /api/nomenclature |
| `POST` | `/api/nomenclature/batch` | POST /api/nomenclature/batch |
| `POST` | `/api/nomenclature/preview` | POST /api/nomenclature/preview |
| `POST` | `/api/nomenclature/reset` | POST /api/nomenclature/reset |
| `POST` | `/api/nomenclature/update` | POST /api/nomenclature/update |
| `GET` | `/api/ref-options` | GET /api/ref-options |
| `GET` | `/api/settings/categories` | GET /api/settings/categories |
| `POST` | `/api/settings/delete` | POST /api/settings/delete |
| `POST` | `/api/settings/export` | POST /api/settings/export |
| `POST` | `/api/settings/import` | POST /api/settings/import |
| `GET` | `/api/settings/list` | GET /api/settings/list |
| `GET` | `/api/settings/nomenclature` | GET /api/settings/nomenclature |
| `POST` | `/api/settings/nomenclature/batch` | POST /api/settings/nomenclature/batch |
| `POST` | `/api/settings/nomenclature/preview` | POST /api/settings/nomenclature/preview |
| `POST` | `/api/settings/nomenclature/reset` | POST /api/settings/nomenclature/reset |
| `POST` | `/api/settings/nomenclature/update` | POST /api/settings/nomenclature/update |
| `POST` | `/api/settings/reveal` | POST /api/settings/reveal |
| `POST` | `/api/settings/set` | POST /api/settings/set |
| `GET` | `/api/webhooks` | GET /api/webhooks |
| `POST` | `/api/webhooks/create` | POST /api/webhooks/create |
| `POST` | `/api/webhooks/delete` | POST /api/webhooks/delete |
| `GET` | `/api/webhooks/get` | GET /api/webhooks/get |
| `POST` | `/api/webhooks/test` | POST /api/webhooks/test |
| `POST` | `/api/webhooks/update` | POST /api/webhooks/update |
| `GET` | `/branding-assets/{slot}` | Read a Go branding image |

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Release archive `releases/settings/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- `/api/matrices*` routes from legacy `api_settings.php` are deferred v1.1 (`0` OpenAPI paths).
