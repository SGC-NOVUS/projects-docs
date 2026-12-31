---
id: module-sgc-nova-manual
cluster: novus-os
category: modules-modules-sgc-nova
order: 40
status: transitional
version: 1.1.1
title: SGC N.O.V.A Assistant — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module sgc-nova.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/manual.md
managed_by: sync_private_docs
---
# SGC N.O.V.A Assistant — User & Operator Manual

> **Status:** Transitional (Active Go HTTPS proxy · legacy PHP shims broken) · **Module ID:** `sgc-nova` · **Version:** `1.1.1`

## 1. Overview

Optional AI assistant widget proxy forwarding operator chat requests over an SSRF-guarded HTTPS client to a configured external endpoint (`ai.nova_endpoint` / `ai.nova_api_key`). Fails closed with `503 nova_not_configured` when unconfigured. Legacy PHP files under `src/Backend/Modules/Nova/` contain broken self-require shims, and `/api/v1/copilot/chat` is absent in Go.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- Authenticated session (endpoint gated by `ai.nova_endpoint` / `ai.nova_api_key` settings; `ai:chat:invoke` / `docs:catalog:read` are legacy manifest strings not seeded in `0014`)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `ai:chat:invoke`
- `docs:catalog:read`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Configure AI endpoint & key:** Under **Administration -> Settings -> Integrations**, set `ai.nova_endpoint` (HTTPS public URL) and `ai.nova_api_key`.
2. **Test invocation:** Send an authenticated `POST /api/v1/ai/nova/chat` request and verify JSON response (or confirm fail-closed `503` when intentionally disabled).
3. **Avoid legacy PHP paths:** Do not invoke `Modules/Nova/` PHP shims directly.

## 4. Environment & Runtime Controls

- `GEMINI_API_KEY`
- `GEMINI_MODEL`
- `OPENAI_API_KEY`
- `OPENAI_BASE_URL`
- `OPENAI_MODEL`

## 5. Active Control-Plane Endpoints (2 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/v1/ai/nova/chat` | POST /api/v1/ai/nova/chat |
| `POST` | `/api/v1/ai/nova/gateway/chat` | POST /api/v1/ai/nova/gateway/chat |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| `503 nova_not_configured` | Expected fail-closed response when `ai.nova_endpoint` or `ai.nova_api_key` is not configured in settings/integrations. |
| 404 on `/api/v1/copilot/chat` | Legacy route name not carried over to Go; use `/api/v1/ai/nova/chat`. |
| SSRF rejection | `ai.nova_endpoint` must be a valid HTTPS endpoint and cannot target private/loopback IP ranges. |

## 7. Known Caveats

- Transitional state: 3 broken self-require PHP shims in `src/Backend/Modules/Nova/`, duplicated `NovaWidget.vue` (`Copilot/` vs `Nova/`).
- Version drift: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`), and `releases/sgc-nova/1.1.1/` (signed `.sig.json` present; orphan `1.0.1/` removed).
- Permissions use colon syntax (`ai:chat:invoke`, `docs:catalog:read`).

## 8. Related Guides

- `panel-core/docs/knowledge-base/known-limitations.md`
