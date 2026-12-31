---
id: panel-core-manual-infrastructure-cloud-remediation-postmortem-template
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Cloud Remediation Postmortem Template
description: This template standardizes incident postmortems for cloud remediation
  reliability governance.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_postmortem_template.md
managed_by: sync_private_docs
---
# Cloud Remediation Postmortem Template

This template standardizes incident postmortems for cloud remediation reliability governance.

## Document Metadata

- Incident ID:
- Release Window:
- Date (UTC):
- Incident Commander:
- Postmortem Owner:
- Reliability Reviewer:
- Severity:

## Incident Summary

- What happened:
- Customer impact:
- Detection method:
- Time to detect:
- Time to mitigate:

## Timeline (UTC)

- T0 detected:
- T1 triage started:
- T2 containment:
- T3 mitigation complete:
- T4 service stabilized:

## SLI and Error Budget Impact

- remediation_success_rate (before/after):
- mttr_connectivity_restore_minutes (before/after):
- rollback_success_rate (before/after):
- false_open_rate (before/after):
- Error budget burn contribution:

## Root Cause Analysis

- Primary root cause:
- Contributing factors:
- Why detection did/did not trigger earlier:
- Why controls did/did not prevent impact:

## Control Validation

- Feature flag / kill-switch behavior:
- Rollout wave gate behavior:
- Signature / audit / replay fail-closed behavior:
- Rollback verification behavior:

## Corrective Actions

- Immediate fixes:
- Long-term fixes:
- Owner and due date per action:
- Verification method:

## Reliability Review Cadence

- Weekly reliability review: every Wednesday 10:00 UTC.
- Monthly deep-dive review: first Monday of each month 09:00 UTC.
- Required attendees: release manager, reliability owner, cloud remediation owner.
- Mandatory inputs: latest two SLO windows, active error budget status, open P0/P1 actions.

## Closure Criteria

- All P0 actions closed.
- P1 actions have committed owners and due dates.
- No unresolved release blocker in Quality Overview.
- Runbook updates merged when process gaps are identified.
