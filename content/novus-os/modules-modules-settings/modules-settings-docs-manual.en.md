---
id: module-settings-manual
cluster: novus-os
category: modules-modules-settings
order: 40
status: active
version: 1.1.0
title: Platform Settings, Branding, Nomenclature & Integrations — User & Operator
  Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module settings.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/manual.md
managed_by: sync_private_docs
---
# Platform Settings, Branding, Nomenclature & Integrations — User & Operator Manual

> **Status:** Active (Go control-plane · `matrices` deferred v1.1) · **Module ID:** `settings` · **Version:** `1.1.0`

## 1. Overview

Central control-plane configuration module covering Core settings, Branding/Themes (`branding-assets/{slot}`), canonical ID Nomenclature (`NID`, `NOD`, `NGP`, `SVC`, `WEB`, `TRX`, `TCK`, `AUD`, etc., backed by monotonic PostgreSQL 18 shared/individual counters), Integrations Vault (Cloudflare, SMTP, Telegram, AI), Webhooks, and Reference Options.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.settings.manage`
- `platform.api_token.reveal` (critical)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.settings.read`
- `platform.settings.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Configure Branding:** Open **Administration -> Settings -> Appearance**, set platform name, upload logo (`<= 3 MiB`), and toggle Light/Dark defaults.
2. **Tune Nomenclature carefully:** Open **Settings -> Nomenclature**. Switch individual sequences only when custom prefix/width/step is required; remember counters are strictly monotonic and cannot move backward.
3. **Set up SMTP & Integrations:** Configure mail gateway credentials using organizational mailboxes (e.g., `security@domain.com`, `notify@domain.com`) and run health checks.
4. **Configure SSO:** Switch to the Authentication/SSO tab (documented in `novus-id` and `panel-core/docs/operators/sso-and-novus-id.md`).

## 4. Environment & Runtime Controls

- `CLOUDFLARE_API_TOKEN`
- `TELEGRAM_BOT_TOKEN`
- `GEMINI_API_KEY`
- `OPENAI_API_KEY`
- `NOVUS_PANEL_ENV_FILE`

## 5. Active Control-Plane Endpoints (40 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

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

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `409 counter_value_would_repeat_id` | Attempted to decrease a nomenclature counter below an already-issued value. Set a value >= current high-water mark. |
| Logo upload returns 413 | Ensure uploaded branding image is within Nginx's `3 MiB` limit on `/api/branding/upload`. |
| Theme mismatch after manual DB edit | `themes.css` aliases both `neon_blue`/`neon-blue` and `midnight`/`nebula`; ensure `active_theme` uses `[a-z0-9_-]` only. |

## 7. Known Caveats

- Release archive `releases/settings/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- `/api/matrices*` routes from legacy `api_settings.php` are deferred v1.1 (`0` OpenAPI paths).

## 8. Related Guides

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/frontend-and-i18n.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
