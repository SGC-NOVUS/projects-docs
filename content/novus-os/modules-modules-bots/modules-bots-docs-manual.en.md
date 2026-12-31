---
id: module-bots-manual
cluster: novus-os
category: modules-modules-bots
order: 40
status: deferred-v1.1
version: 1.0.0
title: Telegram Bots Platform — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module bots.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/manual.md
managed_by: sync_private_docs
---
# Telegram Bots Platform — User & Operator Manual

> **Status:** Deferred v1.1 (fail-closed in Go) · **Module ID:** `bots` · **Version:** `1.0.0`

## 1. Overview

Planned platform for managing Telegram bots, bot command menus, webhooks, profile settings, and Telegram Stars payment invoices/refunds. Legacy PHP and Vue assets exist on disk, but the Go control-plane intentionally omits all `/api/bots/telegram/*` endpoints until a typed Agent contract ships.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.bots.read` (seeded in `0014`, runtime deferred v1.1)
- `platform.bots.manage` (seeded in `0014`, runtime deferred v1.1)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.bots.read`
- `platform.bots.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. Do not expect `/services/bots` or `/api/bots/telegram/*` to respond in `panel-core` `0.12.1-dev` — all requests are intentionally fail-closed.
2. To enable outbound Telegram alerts today, configure `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in `panel-core` **Administration -> Settings -> Integrations**.
3. When tracking v1.1 readiness, check `panel-core/core-go/cmd/audit-go-openapi/main.go` and `panel-core/docs/knowledge-base/known-limitations.md`.

## 4. Environment & Runtime Controls

- `TELEGRAM_BOT_TOKEN` *(platform alerts only)*
- `TELEGRAM_CHAT_ID` *(platform alerts only)*
- `NOVUS_TELEGRAM_CALLBACK_TOKEN` *(callback verification)*

## 5. Active Control-Plane Endpoints (0 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

No active Go HTTP routes exist for this module in `panel-core` `0.12.1-dev` (`docs/openapi.yaml` has `paths: {}`).

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| 404 / missing `/api/bots/telegram/*` routes | Expected behavior in `0.12.1-dev`. Bots management is deferred v1.1 until a typed Agent contract is implemented. |
| Bots menu item missing from sidebar | Expected — `AppShell.vue` omits deferred v1.1 modules from `NAV_GROUPS`. |

## 7. Known Caveats

- Deferred v1.1 — zero active Go routes and zero OpenAPI 3.1 paths (`paths: {}`).
- Unused legacy `grammy` dependency remains in `panel-core/package.json` during cleanup.
- Legacy PHP files in `src/Backend/` are reference-only and not executed by `novus-panel`.

## 8. Related Guides

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/api-reference/rest_endpoints.md`
