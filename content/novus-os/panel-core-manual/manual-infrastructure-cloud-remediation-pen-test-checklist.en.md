---
id: panel-core-manual-infrastructure-cloud-remediation-pen-test-checklist
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Cloud Remediation Pen-Test Checklist
description: This checklist defines fail-closed negative scenarios for the Azure cloud
  remediation preview path.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_pen_test_checklist.md
managed_by: sync_private_docs
---
# Cloud Remediation Pen-Test Checklist

This checklist defines fail-closed negative scenarios for the Azure cloud remediation preview path.

## Scope

- Apply/rollback preview contracts for `/api/agents/network/cloud/remediate/*`
- Signed remediation jobs
- Immutable audit trail integrity
- SIEM export hook policy
- Agent ingress signed transport replay/time-window guards

## Required Negative Scenarios

- Unmanaged mutation attempt is denied with `azure_nsg_unmanaged_rule_mutation_denied`.
- Permanent mode without approval token is denied with `azure_nsg_approval_token_required`.
- Permanent mode with mismatched approval token is denied with `azure_nsg_approval_token_invalid`.
- Idempotency mismatch is denied with `azure_nsg_idempotency_key_mismatch`.
- Missing remediation job signature is denied with `azure_nsg_job_signature_missing`.
- Invalid remediation job signature is denied with `azure_nsg_job_signature_invalid`.
- Missing immutable audit trail is denied with `azure_nsg_audit_trail_missing`.
- Invalid immutable audit trail is denied with `azure_nsg_audit_trail_invalid`.
- Required SIEM hook without endpoint is denied with `azure_nsg_siem_hook_required`.
- Invalid SIEM hook endpoint format is denied with `azure_nsg_siem_hook_invalid`.
- Replayed signed ingress is denied with `signature_replayed`.
- Stale signed ingress timestamp is denied with `timestamp_out_of_window`.
- Future-skew signed ingress timestamp is denied with `timestamp_in_future`.

## Quality Lane Command

Run the focused negative scenario lane:

```bash
bash tools/quality/cloud_pen_test_negative_scenarios_check.sh
```

Artifacts produced in `storage/tmp/release-quality/`:

- `cloud_pen_test_checklist.md`
- `cloud_pen_test_phpunit.log`

The lane must remain fail-closed: any missing scenario evidence or failing test must fail the release-quality workflow.
