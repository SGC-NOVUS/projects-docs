---
id: module-settings-public
cluster: novus-os
category: modules-modules-settings
order: 20
status: active
version: 1.1.0
title: Platform Settings, Branding, Nomenclature & Integrations — Public Summary
description: Central control-plane configuration module covering Core settings, Branding/Themes
  (`branding-assets/{slot}`), canonical ID Nomenclature (`NID`, `NOD`, `NGP`, `SVC`,
  `WEB`,...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/public.en.md
managed_by: sync_private_docs
---
# Platform Settings, Branding, Nomenclature & Integrations

- **Module ID:** `settings`
- **Status:** Active (Go control-plane · `matrices` deferred v1.1)
- **Version:** `1.1.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 40 paths (40 operations)

## Summary

Central control-plane configuration module covering Core settings, Branding/Themes (`branding-assets/{slot}`), canonical ID Nomenclature (`NID`, `NOD`, `NGP`, `SVC`, `WEB`, `TRX`, `TCK`, `AUD`, etc., backed by monotonic PostgreSQL 18 shared/individual counters), Integrations Vault (Cloudflare, SMTP, Telegram, AI), Webhooks, and Reference Options.

## Capabilities

- Read/update core settings (`/api/settings/*`), reference options (`/api/ref-options`), and webhooks (`/api/webhooks*`).
- Manage branding text, title template, logo upload, and served assets (`/api/branding*`, `GET /branding-assets/{slot}`).
- Configure shared and per-type ID counters, prefixes, padding, step ranges, previews, and resets (`/api/nomenclature*`, `/api/settings/nomenclature*`, `/api/instances/next-id`).
- Manage encrypted integration secrets (`/api/integrations/*`: Cloudflare DNS, SMTP, Telegram, optional AI endpoints).

## Current Limitations & Caveats

- Release archive `releases/settings/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- `/api/matrices*` routes from legacy `api_settings.php` are deferred v1.1 (`0` OpenAPI paths).

## Permissions

- `platform.settings.read`
- `platform.settings.manage`
