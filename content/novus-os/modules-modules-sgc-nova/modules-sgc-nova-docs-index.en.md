---
id: module-sgc-nova-index
cluster: novus-os
category: modules-modules-sgc-nova
order: 10
status: transitional
version: 1.1.1
title: SGC N.O.V.A Assistant
description: Optional AI assistant widget proxy forwarding operator chat requests
  over an SSRF-guarded HTTPS client to a configured external endpoint (`ai.nova_endpoint`
  / `ai.nova_api_...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/index.md
managed_by: sync_private_docs
---
# SGC N.O.V.A Assistant

> **Status:** Transitional (Active Go HTTPS proxy · legacy PHP shims broken) · **Module ID:** `sgc-nova` · **Disk Version:** `1.1.1` · **Registry Version:** `1.0.0`

Optional AI assistant widget proxy forwarding operator chat requests over an SSRF-guarded HTTPS client to a configured external endpoint (`ai.nova_endpoint` / `ai.nova_api_key`). Fails closed with `503 nova_not_configured` when unconfigured. Legacy PHP files under `src/Backend/Modules/Nova/` contain broken self-require shims, and `/api/v1/copilot/chat` is absent in Go.

## Key Capabilities

- Forward authenticated operator chat messages to a configured HTTPS AI endpoint via `POST /api/v1/ai/nova/chat` or `/api/v1/ai/nova/gateway/chat`.
- Respect optional `GEMINI_API_KEY` / `OPENAI_API_KEY` integration settings stored encrypted.
- `/api/v1/copilot/chat` (declared in legacy `Copilot/Routes/api.php`) is **not implemented** in Go.

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 2 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (2 paths, 2 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/knowledge-base/known-limitations.md`
