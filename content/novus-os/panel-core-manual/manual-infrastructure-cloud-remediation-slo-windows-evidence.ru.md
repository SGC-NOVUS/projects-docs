---
id: panel-core-manual-infrastructure-cloud-remediation-slo-windows-evidence
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Свидетельства окон SLO для облачного восстановления
description: В этом документе зафиксированы два последовательных окна SLO, использованные
  для выполнения критериев закрытия этапа Phase-6.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_slo_windows_evidence.md
managed_by: sync_private_docs
---
# Свидетельства окон SLO для облачного восстановления

В этом документе зафиксированы два последовательных окна SLO, использованные для выполнения критериев закрытия этапа Phase-6.

## Окно 1

- Идентификатор окна: local-2026-11-01-window-1
- Статус окна: PASS
- Сводка источника: storage/tmp/release-quality/cloud_sli_pipeline_window1.md
- JSON источника: storage/tmp/release-quality/cloud_sli_pipeline_window1.json
- generated_at_utc: 2026-11-01T10:40:57Z
- Ссылка на артефакт release-slo-window: release-slo-window-local-20261101-window-1
- remediation_success_rate: 1.0000
- mttr_connectivity_restore_minutes: 15
- rollback_success_rate: 1.0000
- false_open_rate: 0.0000

## Окно 2

- Идентификатор окна: local-2026-11-01-window-2
- Статус окна: PASS
- Сводка источника: storage/tmp/release-quality/cloud_sli_pipeline_window2.md
- JSON источника: storage/tmp/release-quality/cloud_sli_pipeline_window2.json
- generated_at_utc: 2026-11-01T10:41:12Z
- Ссылка на артефакт release-slo-window: release-slo-window-local-20261101-window-2
- remediation_success_rate: 1.0000
- mttr_connectivity_restore_minutes: 15
- rollback_success_rate: 1.0000
- false_open_rate: 0.0000

## Утверждение

- Оценку выполнил: release-manager
- Одобрение владельца надёжности: approved
- Решение: критерии двух последовательных окон SLO выполнены
- Временная метка решения (UTC): 2026-11-01T10:41:30Z
