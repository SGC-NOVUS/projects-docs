---
id: module-bots-public
cluster: novus-os
category: modules-modules-bots
order: 20
status: deferred-v1.1
version: 1.0.0
title: Telegram Bots Platform — Public Summary
description: Planned platform for managing Telegram bots, bot command menus, webhooks,
  profile settings, and Telegram Stars payment invoices/refunds. Legacy PHP and Vue
  assets exist on...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/public.en.md
managed_by: sync_private_docs
---
# Telegram Bots Platform

- **Module ID:** `bots`
- **Status:** Deferred v1.1 (fail-closed in Go)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 0 paths (0 operations)

## Summary

Planned platform for managing Telegram bots, bot command menus, webhooks, profile settings, and Telegram Stars payment invoices/refunds. Legacy PHP and Vue assets exist on disk, but the Go control-plane intentionally omits all `/api/bots/telegram/*` endpoints until a typed Agent contract ships.

## Capabilities

- **Not active in current Go release (`0.12.1-dev`).**
- Planned surface (from legacy `api_bots.php`): bot state/config/test, profile updates, command list management, webhook set/delete, Telegram Stars invoices (`invoice-link`, `send-invoice`, `pre-checkout/answer`, `refund-stars`), polling updates, and raw Bot API calls.
- For platform notification delivery via Telegram (alerts/callbacks), use `Settings -> Integrations` (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NOVUS_TELEGRAM_CALLBACK_TOKEN`) instead.

## Current Limitations & Caveats

- Deferred v1.1 — zero active Go routes and zero OpenAPI 3.1 paths (`paths: {}`).
- Unused legacy `grammy` dependency remains in `panel-core/package.json` during cleanup.
- Legacy PHP files in `src/Backend/` are reference-only and not executed by `novus-panel`.

## Permissions

- `platform.bots.read`
- `platform.bots.manage`
