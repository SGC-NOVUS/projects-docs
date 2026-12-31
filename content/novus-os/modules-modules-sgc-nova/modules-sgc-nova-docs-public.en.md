---
id: module-sgc-nova-public
cluster: novus-os
category: modules-modules-sgc-nova
order: 20
status: transitional
version: 1.1.1
title: SGC N.O.V.A Assistant — Public Summary
description: Optional AI assistant widget proxy forwarding operator chat requests
  over an SSRF-guarded HTTPS client to a configured external endpoint (`ai.nova_endpoint`
  / `ai.nova_api_...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/public.en.md
managed_by: sync_private_docs
---
# SGC N.O.V.A Assistant

- **Module ID:** `sgc-nova`
- **Status:** Transitional (Active Go HTTPS proxy · legacy PHP shims broken)
- **Version:** `1.1.1` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 2 paths (2 operations)

## Summary

Optional AI assistant widget proxy forwarding operator chat requests over an SSRF-guarded HTTPS client to a configured external endpoint (`ai.nova_endpoint` / `ai.nova_api_key`). Fails closed with `503 nova_not_configured` when unconfigured. Legacy PHP files under `src/Backend/Modules/Nova/` contain broken self-require shims, and `/api/v1/copilot/chat` is absent in Go.

## Capabilities

- Forward authenticated operator chat messages to a configured HTTPS AI endpoint via `POST /api/v1/ai/nova/chat` or `/api/v1/ai/nova/gateway/chat`.
- Respect optional `GEMINI_API_KEY` / `OPENAI_API_KEY` integration settings stored encrypted.
- `/api/v1/copilot/chat` (declared in legacy `Copilot/Routes/api.php`) is **not implemented** in Go.

## Current Limitations & Caveats

- Transitional state: 3 broken self-require PHP shims in `src/Backend/Modules/Nova/`, duplicated `NovaWidget.vue` (`Copilot/` vs `Nova/`).
- Version drift: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`), and `releases/sgc-nova/1.1.1/` (signed `.sig.json` present; orphan `1.0.1/` removed).
- Permissions use colon syntax (`ai:chat:invoke`, `docs:catalog:read`).

## Permissions

- `ai:chat:invoke`
- `docs:catalog:read`
