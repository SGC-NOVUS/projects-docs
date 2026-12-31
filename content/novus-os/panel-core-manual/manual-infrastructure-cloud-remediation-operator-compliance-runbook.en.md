---
id: panel-core-manual-infrastructure-cloud-remediation-operator-compliance-runbook
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Cloud Remediation Operator Compliance Runbook
description: This runbook defines operator controls for Azure cloud remediation preview
  flow and binds compliance checks to release GO/NO-GO decisions.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_operator_compliance_runbook.md
managed_by: sync_private_docs
---
# Cloud Remediation Operator Compliance Runbook

## Purpose

This runbook defines operator controls for Azure cloud remediation preview flow and binds compliance checks to release GO/NO-GO decisions.

## Scope

- `/api/agents/network/cloud/remediate/plan`
- `/api/agents/network/cloud/remediate/apply`
- `/api/agents/network/cloud/remediate/rollback`
- Signed remediation jobs
- Immutable audit trail
- SIEM export hooks

## Pre-Flight Compliance Controls

- Confirm actor identity (`request_actor`) and ticket/reference (`request_reason`).
- Confirm dry-run scope: target ports, source constraints, provider hint.
- Confirm policy pass: no `azure_nsg_policy_denied`.
- For permanent mode, confirm manual approval token policy path.
- Confirm apply response includes:
  - `job_signature`
  - `audit_trail` (`cloud_remediation_audit_v1`)
  - `siem_export` metadata
- Confirm rollback preview integrity validation remains fail-closed.

## Release GO/NO-GO Binding

GO is allowed only when all conditions are true:

- `release-security-gates-*` artifact exists and status is PASS.
- `release-pen-test-checklist-*` artifact exists and status is PASS.
- Transport smoke readiness is not `NONE` and no critical regression is active.
- No active fail-closed taxonomy regressions in latest release lane.

NO-GO conditions:

- Missing security gates artifact evidence.
- Missing pen-test checklist artifact evidence.
- Any fail-closed control bypass attempt or missing taxonomy evidence.
- Conditional-go on protected release branch without explicit manual approval closure.

## Rollout Wave GO/NO-GO Criteria

Canary (5%) promotion criteria:

- Cloud SLI snapshot present (`release-cloud-sli-*`) and within target.
- `false_open_rate` equals 0 for current release window.
- No active P0 escalation from error budget playbook.

Stage (25%) promotion criteria:

- Canary criteria remain green for one full release window.
- `rollback_success_rate` meets target and rollback lane is PASS.
- Error budget burn is <= 50%.

Full (100%) promotion criteria:

- Stage criteria remain green for one additional release window.
- `remediation_success_rate` and MTTR target are both compliant.
- No unresolved release blocker reason in Quality Overview.

Automatic NO-GO trigger (all waves):

- Missing `release-cloud-sli-*` artifact.
- Missing `release-error-budget-playbook-*` artifact.
- Missing `release-security-gates-*` artifact.

## Emergency Exception Flow

Emergency exceptions are allowed only for incident containment and must be time-bounded.

Required fields:

- Exception ID
- Incident/Ticket ID
- Request actor
- Approver
- Business justification
- Scope (services/routes/nodes)
- Start timestamp (UTC)
- End timestamp (UTC)
- Rollback plan reference
- Post-incident review owner and due date

Mandatory controls:

- Exception TTL must not exceed 24 hours.
- Exception must not disable signature verification or immutable audit validation.
- Every exception execution must emit SIEM event reference.
- Rollback preview must be validated before closure.

## Evidence Collection

Collect and store:

- Release Quality run URL and artifact links.
- Security gates summary and JSON evidence.
- Pen-test checklist report and focused PHPUnit log.
- Quality Overview release-gate summary excerpt.
- Apply/rollback response envelopes (redacted) with `job_id`, `rollback_ref`, `event_ref`.

## Post-Execution Review

- Verify immutable chain continuity (`event_hash`, `chain_hash`).
- Verify SIEM export metadata for apply and rollback events.
- Verify no unauthorized permanent rule path was accepted.
- Record closure outcome in incident or release record.
