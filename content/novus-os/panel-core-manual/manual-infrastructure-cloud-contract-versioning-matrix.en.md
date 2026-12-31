---
id: panel-core-manual-infrastructure-cloud-contract-versioning-matrix
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Cloud Contract Versioning Matrix (v1)
description: This runbook defines compatibility windows and upgrade policy for panel-agent
  connectivity contracts.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_contract_versioning_matrix.md
managed_by: sync_private_docs
---
# Cloud Contract Versioning Matrix (v1)

This runbook defines compatibility windows and upgrade policy for panel-agent connectivity contracts.

## Scope

- Diagnose payloads and response envelopes.
- Cloud remediation plan/apply/rollback payloads.
- Handshake correlation transport fields.

## Version Matrix

| Contract Family | Current | Compatibility Window | Break Change Policy |
|---|---|---|---|
| ConnectivityProfile | v1 | v1 only (strict) | New major version required |
| RemediationJob | v1 | v1 only (strict) | New major version required |
| Diagnose response | v1 | v1 only (strict) | New major version required |
| Cloud remediation apply/rollback | v1 | v1 only (strict) | New major version required |

## Upgrade Policy

- Backward-compatible additions are allowed only as additive optional fields within v1.
- Removal/rename/type-change of existing required fields requires v2 introduction.
- v1 deprecation notice must be published at least 2 release windows before removal.

## Compatibility Rules

- `trace_id`, `started_by`, `approval_mode`, and TTL markers remain stable across v1.
- Fail-closed taxonomy error codes are append-only within v1.
- Unknown fields must not break parser behavior in consumers.

## Governance

- Any contract change requires updates in docs, quality gates, and changelog.
- Release Quality must include JSON schema gate evidence for v1 payload fixtures.
- Quality Overview treats missing contract evidence as release-blocking.
