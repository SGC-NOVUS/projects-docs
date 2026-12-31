---
id: module-bots-index
cluster: novus-os
category: modules-modules-bots
order: 10
status: deferred-v1.1
version: 1.0.0
title: Telegram Bots Platform
description: Planned platform for managing Telegram bots, bot command menus, webhooks,
  profile settings, and Telegram Stars payment invoices/refunds. Legacy PHP and Vue
  assets exist on...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/index.md
managed_by: sync_private_docs
---
# Telegram Bots Platform

> **Status:** Deferred v1.1 (fail-closed in Go) · **Module ID:** `bots` · **Disk Version:** `1.0.0` · **Registry Version:** `1.0.0`

Planned platform for managing Telegram bots, bot command menus, webhooks, profile settings, and Telegram Stars payment invoices/refunds. Legacy PHP and Vue assets exist on disk, but the Go control-plane intentionally omits all `/api/bots/telegram/*` endpoints until a typed Agent contract ships.

## Key Capabilities

- **Not active in current Go release (`0.12.1-dev`).**
- Planned surface (from legacy `api_bots.php`): bot state/config/test, profile updates, command list management, webhook set/delete, Telegram Stars invoices (`invoice-link`, `send-invoice`, `pre-checkout/answer`, `refund-stars`), polling updates, and raw Bot API calls.
- For platform notification delivery via Telegram (alerts/callbacks), use `Settings -> Integrations` (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NOVUS_TELEGRAM_CALLBACK_TOKEN`) instead.

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 0 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (0 paths, 0 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/api-reference/rest_endpoints.md`
