---
id: panel-core-contributing
cluster: novus-os
category: panel-core-panel-core-general
order: 18
status: active
version: 0.12.1-dev
title: Contributing to panel-core
description: Branching, coding standards, documentation gates, OpenAPI parity, i18n
  rules, and security guidelines for panel-core contributors.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/CONTRIBUTING.md
managed_by: sync_private_docs
---
# Contributing to `panel-core`

## Branching & Commits

- Active development branch: **`GO`**
- Conventional commits: `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `security:`
- Do **not** add AI-authorship or AI-generation references to source files, commits, changelogs, manifests, release notes, or documentation.

## Architectural Rules

1. **Control-plane boundary:** Add backend code inside `core-go/internal/domains/<domain>/` and shared primitives in `core-go/internal/platform/`. Never invoke host shell commands, `sudo`, or Docker sockets from Panel handlers — delegate through `novus-agent` gRPC contracts.
2. **Frontend boundary:** Place UI features under `resources/js/modules/<Module>/` using Vue 3.5 SFCs, Pinia, `vue-router` (`resources/js/router/index.ts`), and Tailwind CSS 4.3 semantic tokens from `resources/css/themes.css`. Reserve Alpine.js for Dashboard/Overview live widgets only.
3. **i18n parity:** Route all UI strings through `resources/locales/{en,ru,uk}/`.
4. **OpenAPI parity:** Every added/removed/changed HTTP route must update `docs/api-reference/openapi_3.1.yaml` and pass `go run ./cmd/audit-go-openapi -strict`.
5. **Database migrations:** Write idempotent PostgreSQL 18 migrations under `database/migrations_pg/` using unique numeric prefixes and `UUIDv7` identifiers. Use `SECURITY DEFINER` functions when narrowing privilege boundaries.

## Documentation Standards

- **English SSOT:** Author all repository and public documentation in **English**. Localization (`ru`, `uk`) runs downstream through `projects-docs` and publishes via `POST /api/docs`.
- **Neutral placeholders only:** Never put real production domains, IPs, credentials, or private keys in documentation; use `panel.domain.com`, `id.domain.com`, `docs.domain.com`, `node1.domain.com`, `admin@domain.com`.
- **Honest status labeling:** Mark stubbed, preview-only, or deferred features explicitly (see ADR 0004).
- **Private vs public:** Put audits, migration evidence, and drafts in `docs/dev/` (excluded from `projects-docs` export).
- **Acceptance gate:** Update `CHANGELOG.md` and affected `docs/` in the same change set, with UI coverage, API/CLI/env coverage, and file traceability.

## Required Checks Before Merge

```bash
npm run i18n:parity || true
npm run style:audit || true
cd core-go && go test ./... -count=1 && go vet ./... && go run ./cmd/audit-go-openapi -strict
```

Keep `core-go/go.sum` and `package-lock.json` committed when changing dependencies.
