---
id: panel-core-manual-infrastructure-cloud-remediation-slo-windows-evidence
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Свідчення вікон SLO для хмарного відновлення
description: У цьому документі зафіксовано два послідовні вікна SLO, використані для
  виконання критеріїв закриття етапу Phase-6.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_slo_windows_evidence.md
managed_by: sync_private_docs
---
# Свідчення вікон SLO для хмарного відновлення

У цьому документі зафіксовано два послідовні вікна SLO, використані для виконання критеріїв закриття етапу Phase-6.

## Вікно 1

- Ідентифікатор вікна: local-2026-11-01-window-1
- Статус вікна: PASS
- Зведення джерела: storage/tmp/release-quality/cloud_sli_pipeline_window1.md
- JSON джерела: storage/tmp/release-quality/cloud_sli_pipeline_window1.json
- generated_at_utc: 2026-11-01T10:40:57Z
- Посилання на артефакт release-slo-window: release-slo-window-local-20261101-window-1
- remediation_success_rate: 1.0000
- mttr_connectivity_restore_minutes: 15
- rollback_success_rate: 1.0000
- false_open_rate: 0.0000

## Вікно 2

- Ідентифікатор вікна: local-2026-11-01-window-2
- Статус вікна: PASS
- Зведення джерела: storage/tmp/release-quality/cloud_sli_pipeline_window2.md
- JSON джерела: storage/tmp/release-quality/cloud_sli_pipeline_window2.json
- generated_at_utc: 2026-11-01T10:41:12Z
- Посилання на артефакт release-slo-window: release-slo-window-local-20261101-window-2
- remediation_success_rate: 1.0000
- mttr_connectivity_restore_minutes: 15
- rollback_success_rate: 1.0000
- false_open_rate: 0.0000

## Затвердження

- Оцінку виконав: release-manager
- Схвалення власника надійності: approved
- Рішення: критерії двох послідовних вікон SLO виконано
- Часова мітка рішення (UTC): 2026-11-01T10:41:30Z
