---
id: panel-core-manual-infrastructure-cloud-remediation-sli-pipeline
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Cloud Remediation SLI Pipeline
description: This runbook defines Phase-6 SLI publication for cloud remediation release
  governance.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_sli_pipeline.md
managed_by: sync_private_docs
---
# Cloud Remediation SLI Pipeline

This runbook defines Phase-6 SLI publication for cloud remediation release governance.

## Purpose

Publish a deterministic SLI snapshot on every Release Quality run and block release decisions when SLI evidence is missing.

## Published SLI Metrics

- remediation_success_rate
- mttr_connectivity_restore_minutes
- rollback_success_rate
- false_open_rate

## Cadence

- Trigger: every Release Quality workflow execution.
- Artifact prefix: release-cloud-sli-.
- Summary output: storage/tmp/release-quality/cloud_sli_pipeline_summary.md.
- JSON output: storage/tmp/release-quality/cloud_sli_pipeline.json.

## Execution

Run locally from the repository root:

```bash
bash tools/quality/cloud_sli_pipeline_check.sh \
  storage/tmp/release-quality/cloud_sli_pipeline_summary.md \
  storage/tmp/release-quality/cloud_sli_pipeline.json \
  storage/tmp/release-quality/cloud_sli_pipeline_phpunit.log \
  storage/tmp/release-quality/cloud_sli_pipeline_rollback_phpunit.log
```

## Fail-Closed Conditions

The check returns non-zero and blocks release lane when any condition fails:

- Cloud runtime fail-closed taxonomy drift detected.
- Rollback signature or immutable audit taxonomy drift detected.
- Release Quality workflow does not wire cloud SLI publication paths.
- Quality Overview does not track cloud SLI artifact signal.
- Focused cloud remediation PHPUnit lane fails.
- Rollback-focused PHPUnit lane fails.
- MTTR target gate fails (default target must be <= 30 minutes).

## MTTR Target

- Environment variable: CLOUD_REMEDIATION_MTTR_TARGET_MINUTES.
- Default: 15.
- Gate rule: target must be an integer and <= 30.

## Release Gate Integration

- Release Quality uploads release-cloud-sli-* artifacts.
- Release Quality uploads release-slo-window-* artifacts for each completed SLI publication window.
- Release Quality validates and uploads release-slo-windows-evidence-* artifact from `docs/manual/infrastructure/cloud_remediation_slo_windows_evidence.md`.
- Quality Overview marks release NO-GO when cloud SLI signal is missing.
- Quality Overview marks release NO-GO when two consecutive successful windows with release-slo-window-* evidence are not met.
