---
id: panel-core-reference-index
cluster: novus-os
category: panel-core-panel-core-reference
order: 1
status: active
version: 0.12.1-dev
title: Technical Reference Index
description: Authoritative technical reference for novus-panel and novus-id CLIs,
  environment variables, background workers, PostgreSQL 18 schema/migrations, frontend/i18n,
  and API contracts.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/index.md
managed_by: sync_private_docs
---
# Technical Reference Index

Every table in this section is verified directly against `panel-core` (`branch GO`, `0dc36c7`).

| Reference | Contents |
| --- | --- |
| [CLI Reference](cli.md) | All flags and subcommands for `novus-panel` and `novus-id` |
| [Environment Variables](environment-variables.md) | Complete Go runtime configuration for `novus-panel` and `novus-id` |
| [Background Workers](background-workers.md) | All 14 always-on and 2 conditional goroutines in `novus-panel` |
| [PostgreSQL 18 & Migrations](database-migrations.md) | 3 databases, 83 SQL files (`0001`–`0082`), duplicate `0024_` note, `SECURITY DEFINER` functions |
| [Frontend, Themes & i18n](frontend-and-i18n.md) | Vue 3.5 / Vite 8 / Tailwind 4.3 stack, `themes.css` vs `themeCatalog.js`/DB discrepancy, 5,249 locale keys, deferred modules |
| [Public Nomenclature & ID Sequences](nomenclature.md) | Dual-layer UUIDv7 + monotonic `NID`/`NOD`/`NGP`/`SVC`/`WEB`/`TRX`/`TCK`/`AUD` counters (`0015`–`0018`) |
| [Authentication & OIDC](../api-reference/authentication.md) | Bearer/cookie sessions, Passkeys, TOTP, External/Own OIDC, owned OAuth2 apps (`0082`) |
| [gRPC Agent Contract](../api-reference/grpc_agent_contract.md) | 5 services, HMAC/mTLS, `NovusFileSystem` status |
| [REST Endpoints](../api-reference/rest_endpoints.md) | Domain-grouped route map (597 `novus-panel` + 80 `novus-id`) |
| [Integration Examples](../api-reference/integration_examples.md) | OIDC/PKCE S256, API keys, and webhook examples |
| [OpenAPI 3.1 Specification](../api-reference/openapi_3.1.yaml) | Canonical HTTP schema verified by `audit-go-openapi -strict` |
| [AsyncAPI WebSocket Spec](../api/asyncapi.ws.yaml) | Ticket-gated PTY and streaming endpoints |
