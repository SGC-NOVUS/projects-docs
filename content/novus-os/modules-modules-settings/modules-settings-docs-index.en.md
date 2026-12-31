---
id: module-settings-index
cluster: novus-os
category: modules-modules-settings
order: 10
status: active
version: 1.1.0
title: Platform Settings, Branding, Nomenclature & Integrations
description: Central control-plane configuration module covering Core settings, Branding/Themes
  (`branding-assets/{slot}`), canonical ID Nomenclature (`NID`, `NOD`, `NGP`, `SVC`,
  `WEB`,...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/index.md
managed_by: sync_private_docs
---
# Platform Settings, Branding, Nomenclature & Integrations

> **Status:** Active (Go control-plane · `matrices` deferred v1.1) · **Module ID:** `settings` · **Disk Version:** `1.1.0` · **Registry Version:** `1.0.0`

Central control-plane configuration module covering Core settings, Branding/Themes (`branding-assets/{slot}`), canonical ID Nomenclature (`NID`, `NOD`, `NGP`, `SVC`, `WEB`, `TRX`, `TCK`, `AUD`, etc., backed by monotonic PostgreSQL 18 shared/individual counters), Integrations Vault (Cloudflare, SMTP, Telegram, AI), Webhooks, and Reference Options.

## Key Capabilities

- Read/update core settings (`/api/settings/*`), reference options (`/api/ref-options`), and webhooks (`/api/webhooks*`).
- Manage branding text, title template, logo upload, and served assets (`/api/branding*`, `GET /branding-assets/{slot}`).
- Configure shared and per-type ID counters, prefixes, padding, step ranges, previews, and resets (`/api/nomenclature*`, `/api/settings/nomenclature*`, `/api/instances/next-id`).
- Manage encrypted integration secrets (`/api/integrations/*`: Cloudflare DNS, SMTP, Telegram, optional AI endpoints).

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 40 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (40 paths, 40 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/frontend-and-i18n.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
