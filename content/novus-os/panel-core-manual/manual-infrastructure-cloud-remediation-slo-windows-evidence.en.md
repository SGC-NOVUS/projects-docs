---
id: panel-core-manual-infrastructure-cloud-remediation-slo-windows-evidence
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Cloud Remediation SLO Windows Evidence
description: This document records two consecutive SLO windows used to satisfy Phase-6
  closure criteria.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_slo_windows_evidence.md
managed_by: sync_private_docs
---
# Cloud Remediation SLO Windows Evidence

This document records two consecutive SLO windows used to satisfy Phase-6 closure criteria.

## Window 1

- Window ID: local-2026-11-01-window-1
- Window status: PASS
- Source summary: storage/tmp/release-quality/cloud_sli_pipeline_window1.md
- Source json: storage/tmp/release-quality/cloud_sli_pipeline_window1.json
- generated_at_utc: 2026-11-01T10:40:57Z
- release-slo-window artifact reference: release-slo-window-local-20261101-window-1
- remediation_success_rate: 1.0000
- mttr_connectivity_restore_minutes: 15
- rollback_success_rate: 1.0000
- false_open_rate: 0.0000

## Window 2

- Window ID: local-2026-11-01-window-2
- Window status: PASS
- Source summary: storage/tmp/release-quality/cloud_sli_pipeline_window2.md
- Source json: storage/tmp/release-quality/cloud_sli_pipeline_window2.json
- generated_at_utc: 2026-11-01T10:41:12Z
- release-slo-window artifact reference: release-slo-window-local-20261101-window-2
- remediation_success_rate: 1.0000
- mttr_connectivity_restore_minutes: 15
- rollback_success_rate: 1.0000
- false_open_rate: 0.0000

## Sign-Off

- Evaluated by: release-manager
- Reliability owner approval: approved
- Decision: two consecutive SLO windows criteria met
- Decision timestamp (UTC): 2026-11-01T10:41:30Z
