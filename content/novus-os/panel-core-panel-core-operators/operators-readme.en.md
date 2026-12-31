---
id: panel-core-operators-index
cluster: novus-os
category: panel-core-panel-core-operators
order: 1
status: active
version: 0.12.1-dev
title: Operators Guide & Runbook Library
description: Modular Day-0, Day-1, Day-2, Security/Rotation, and Disaster Recovery
  runbooks for operating NOVUS-OS (Go) in production.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/README.md
managed_by: sync_private_docs
---
# Operators Guide & Runbook Library

This directory splits production operations into focused, repeatable runbooks following a consistent format: **Prerequisites → Risk → Procedure → Verification → Rollback**.

*(The historical monolithic Russian PHP→Go cutover log is archived at `docs/dev/archive/ru-snapshots/operators_README_ru.md`.)*

## Runbook Index

| Lifecycle | Runbook | Purpose |
| --- | --- | --- |
| **Day-0 / Day-1** | [Deployment & Services](deployment-and-services.md) | Systemd units, Nginx templates, PG-only mode, health verification |
| **Day-1** | [SSO, External OIDC & NOVUS•ID TLS](sso-and-novus-id.md) | Dynamic `sso_external` hot-reload, `enforce_panel_login`, `?local=1`, one-click NOVUS•ID TLS/Nginx provisioning |
| **Day-2** | [Agent Pairing, mTLS & Updates](nodes-and-agent-updates.md) | Adding remote nodes, mTLS CA, `seal-node-grpc-secrets`, GitHub release check & `UpdateAgent` |
| **Day-2** | [Database Migrations & Backup/DR](databases-and-dr.md) | `migrate-postgres.sh`, duplicate `0024_`, Restore Drills, off-host secret backups, recovery |
| **Security** | [Key, Certificate & JWKS Rotation](key-and-cert-rotation.md) | Rotating `master.sealed`, `node.kek`, `active.pem`/JWKS, mTLS certs, and OAuth2 secrets |
| **Incident** | [Cloud Remediation Playbooks](../manual/infrastructure/cloud_remediation_operator_compliance_runbook.md) | SLI/SLO, error budgets, pen-test checklist, and postmortem templates |

For CLI flags and env vars referenced in these runbooks, see [CLI Reference](../reference/cli.md) and [Environment Variables](../reference/environment-variables.md).
