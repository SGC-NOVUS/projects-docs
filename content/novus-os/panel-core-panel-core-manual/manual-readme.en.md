---
id: panel-core-manual-readme
cluster: novus-os
category: panel-core-panel-core-manual
order: 5
status: active
version: 0.12.1-dev
title: Manual Index & CI-Pinned Runbooks
description: Navigation index pointing to the canonical User Guide (docs/user/), CI-pinned
  cloud remediation runbooks, databases.md, and novus_id.md.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/README.md
managed_by: sync_private_docs
---
# Manual Index

The complete, up-to-date English **User Guide** covering every active screen, tab, modal, field, validation rule, role, permission, and workflow lives in **[`docs/user/`](../user/index.md)**:

- [User Guide Index & Shell Anatomy](../user/index.md)
- [Account, NOVUS•ID & Authentication](../user/account-and-auth.md)
- [Roles, Permissions & Access Control (all 53 seeded keys)](../user/roles-and-access.md)
- [Overview, Monitoring & IMS](../user/overview-monitoring-ims.md)
- [Infrastructure: Nodes, Docker & Websites](../user/infrastructure-workflows.md)
- [Resources: Databases, Files & Backups](../user/resources-workflows.md)
- [System & Administration](../user/administration.md)
- [End-to-End Journeys](../user/end-to-end-journeys.md)

## Retained Reference & CI-Pinned Manuals

The following files stay at their canonical `docs/manual/` paths because repository quality scripts and workflows check them directly:

- [Databases Operational Summary](resources/databases.md) *(checked by `docs_contract_coverage_check.mjs`)*
- [NOVUS•ID Operational Summary](system/novus_id.md) *(checked by `docs_contract_coverage_check.mjs`)*
- [Cloud Contract Versioning Matrix](infrastructure/cloud_contract_versioning_matrix.md) *(checked by `release-quality.yml`)*
- [Cloud Remediation Operator Compliance Runbook](infrastructure/cloud_remediation_operator_compliance_runbook.md)
- [Cloud Remediation Error Budget Playbook](infrastructure/cloud_remediation_error_budget_playbook.md)
- [Cloud Remediation Pen-Test Checklist](infrastructure/cloud_remediation_pen_test_checklist.md)
- [Cloud Remediation Postmortem Template](infrastructure/cloud_remediation_postmortem_template.md)
- [Cloud Remediation SLI Pipeline](infrastructure/cloud_remediation_sli_pipeline.md)
- [Cloud Remediation SLO Windows Evidence](infrastructure/cloud_remediation_slo_windows_evidence.md)
- [Cloud Remediation Steady-State Handover](infrastructure/cloud_remediation_steady_state_handover.md)

## External Module Specifications

Per-module documentation, file inventories, and extracted OpenAPI 3.1 slices live in `SGC-NOVUS/modules` (`modules/<slug>/docs/`).

> **Historical note:** Superseded Russian/PHP-era manual pages have been archived under `docs/dev/archive/manual-legacy-2026-12/`.
