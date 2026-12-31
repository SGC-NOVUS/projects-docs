---
id: panel-core-manual-infrastructure-cloud-remediation-steady-state-handover
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Cloud Remediation Steady-State Ops Handover Runbook
description: This runbook formalizes handover from rollout execution to steady-state
  operations.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_steady_state_handover.md
managed_by: sync_private_docs
---
# Cloud Remediation Steady-State Ops Handover Runbook

This runbook formalizes handover from rollout execution to steady-state operations.

## Handover Scope

- Cloud remediation runtime gates and rollout controls.
- SLI pipeline and two-window SLO governance.
- Error budget policy and escalation obligations.
- Operator postmortem and reliability review cadence.

## Required Evidence Before Sign-Off

- release-security-gates-* artifact present and green.
- release-cloud-sli-* artifact present and green.
- release-slo-window-* evidence available for two successful windows.
- release-error-budget-playbook-* artifact present.
- release-postmortem-template-* artifact present.

## Operational Ownership

- Service owner:
- Reliability owner:
- Release manager:
- On-call rotation reference:
- Escalation channel:

## Signed Acceptance

- Handover ticket/reference:
- Approved by (name/role):
- Approval timestamp (UTC):
- Effective from (UTC):
- Review expiry (UTC):

## Steady-State Cadence

- Weekly operations review: every Tuesday 09:30 UTC.
- Weekly reliability review: every Wednesday 10:00 UTC.
- Monthly governance review: first Monday 09:00 UTC.

## Exit Criteria for Handover Completion

- All required evidence links attached.
- No active release blocker in Quality Overview.
- Open P0 items count is zero.
- Open P1 items have owners and due dates.
- Signed acceptance section fully completed.
