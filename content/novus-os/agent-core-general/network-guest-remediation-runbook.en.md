---
id: agent-core-network-guest-remediation-runbook
cluster: novus-os
category: agent-core-general
order: 100
status: active
version: 0.12.1-dev
title: Network Guest Remediation Runbook
description: 'This runbook covers Phase 3 guest remediation flow for nftables-only
  preview path: - plan - apply - rollback'
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/NETWORK_GUEST_REMEDIATION_RUNBOOK.md
managed_by: sync_private_docs
---
# Network Guest Remediation Runbook

## Scope

This runbook covers Phase 3 guest remediation flow for nftables-only preview path:
- plan
- apply
- rollback

Boundary:
- Agent executes only host-local guest remediation semantics.
- Panel orchestrates via typed API/gRPC transport.
- No direct cloud perimeter mutation is part of this runbook.

## Safety Model

- Fail-closed request validation is mandatory.
- Guest scope is isolated to target `inet novus_filter`.
- Docker/KVM chain mutation is forbidden by contract and tests.
- Preview-safe mode is active for this slice: no production nft mutation outside managed preview semantics.
- Apply requires explicit `approval_token`.

## Operator Prerequisites

- Operator has panel permissions for remediation actions.
- Agent is online and paired.
- API auth is available (bearer token or session).

Optional smoke vars for route-aware validation:
- `SMOKE_REMEDIATION_E2E=1`
- `SMOKE_REMEDIATION_AGENT_ID=<agent-id>`
- `SMOKE_BEARER_TOKEN=<panel-bearer>`

## Standard Flow

### 1. Build Plan

Panel endpoint:
- `POST /api/agents/network/remediate/plan`

Minimal request body:
```json
{
  "agent_id": "node-1",
  "policy_id": "phase3-ops"
}
```

Expected result:
- `ok=true`
- `data.plan.plan_id` is present
- guest steps target `inet novus_filter`

### 2. Apply Plan

Panel endpoint:
- `POST /api/agents/network/remediate/apply`

Minimal request body:
```json
{
  "agent_id": "node-1",
  "plan_id": "<plan_id>",
  "approval_token": "approved",
  "mode": "jit"
}
```

Expected success result:
- `ok=true`
- `data.apply.status=planned_only_no_mutation`
- `data.apply.job_id` is present

### 3. Rollback

Panel endpoint:
- `POST /api/agents/network/remediate/rollback`

Minimal request body:
```json
{
  "agent_id": "node-1",
  "job_id": "<job_id>"
}
```

Expected first rollback result:
- `ok=true`
- `data.rollback.rollback_result=rollback_preview_completed`

Expected repeated rollback result (idempotent):
- `ok=true`
- `data.rollback.rollback_result=rollback_preview_already_completed`

## Partial-Failure Compensation Procedure

To validate compensating behavior:

1. Call apply with:
```json
{
  "agent_id": "node-1",
  "plan_id": "<plan_id>",
  "approval_token": "simulate_partial_failure",
  "mode": "jit"
}
```

2. Confirm response:
- `status=rolled_back_after_partial_failure`
- `failures[]` is non-empty
- `job_id` is empty (no stale lock)

3. Retry apply with normal token (`approved`) and confirm:
- `status=planned_only_no_mutation`
- new non-empty `job_id`

## TTL Lifecycle Operational Notes

- Expired plan/job state is pruned automatically.
- Stale `plan_id -> job_id` idempotency mappings are pruned with job expiration.
- After TTL cleanup, apply can be retried deterministically.

## Troubleshooting Matrix

| Symptom | Check | Expected | Likely Cause | Action |
|---|---|---|---|---|
| `agent_id_required` | Request body | non-empty `agent_id` | missing field | Send valid `agent_id`. |
| `plan_id_required` | Apply body | non-empty `plan_id` | missing field | Re-run plan and pass returned `plan_id`. |
| `approval_token_required` | Apply body | non-empty token | token absent | Provide `approval_token` (or simulation token only for tests). |
| `job_id_required` | Rollback body | non-empty `job_id` | missing field | Use `job_id` from successful apply. |
| `plan_not_found` | plan freshness | active `plan_id` exists | expired or unknown plan | Rebuild plan and re-apply. |
| `plan_expired` | plan TTL | current time < plan expiry | TTL exceeded | Re-run plan before apply. |
| `plan_node_mismatch` | node identity | plan and apply node match | wrong node on apply | Use same node as in plan. |
| `job_not_found` | rollback reference | active `job_id` exists | unknown/expired job | Re-apply to get fresh `job_id`. |
| `job_node_mismatch` | node identity | rollback node equals apply node | wrong node on rollback | Roll back from same node identity. |
| `apply_mode_invalid` | apply mode | `jit` or `permanent` | unsupported mode | Use supported mode values only. |
| `already_applied_no_mutation` | apply replay | same plan applied before | expected idempotent replay | Reuse returned `job_id`; no extra action needed. |
| `rollback_preview_already_completed` | rollback replay | rollback repeated | expected idempotent replay | Treat as success; no extra action needed. |
| `rolled_back_after_partial_failure` | apply status | compensation completed | simulated or real partial failure path | Inspect `failures[]`, then retry apply with valid token. |

## Evidence Commands

Route-aware remediation smoke (panel path):
```bash
SMOKE_REMEDIATION_E2E=1 SMOKE_REMEDIATION_AGENT_ID=<agent-id> SMOKE_BEARER_TOKEN=<panel-bearer> bash tools/quality/frontend_route_e2e_smoke.sh
```

Agent grpc smoke (daemon path):
```bash
cd agent-core && go test ./internal/grpcserver -count=1
```

## Exit Criteria

Runbook usage is considered healthy when:
- plan/apply/rollback path is successful end-to-end
- idempotent apply/rollback behavior is preserved
- partial-failure compensation path is understood and recoverable
- no Docker/KVM chain mutation is observed in remediation step payloads
