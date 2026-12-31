---
id: panel-core-manual-infrastructure-cloud-remediation-pen-test-checklist
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: "Контрольный список пентеста для облачного исправления (Cloud Remediation)"
description: "Этот контрольный список определяет негативные сценарии с отказом по умолчанию (fail-closed) для пути предпросмотра облачного исправления Azure."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_pen_test_checklist.md
managed_by: sync_private_docs
translation_status: translated
---
# Контрольный список пентеста для облачного исправления (Cloud Remediation)

Этот контрольный список определяет негативные сценарии с отказом по умолчанию (fail-closed) для пути предпросмотра облачного исправления Azure.

## Область охвата

- Контракты предпросмотра применения/отката для `/api/agents/network/cloud/remediate/*`
- Подписанные задания исправления
- Целостность неизменяемого журнала аудита
- Политика хука экспорта SIEM
- Защита от повтора и проверка временного окна для подписанного входящего транспорта агента

## Обязательные негативные сценарии

- Попытка неуправляемого изменения отклоняется с кодом `azure_nsg_unmanaged_rule_mutation_denied`.
- Постоянный режим без токена одобрения отклоняется с кодом `azure_nsg_approval_token_required`.
- Постоянный режим с несовпадающим токеном одобрения отклоняется с кодом `azure_nsg_approval_token_invalid`.
- Несовпадение ключа идемпотентности отклоняется с кодом `azure_nsg_idempotency_key_mismatch`.
- Отсутствующая подпись задания исправления отклоняется с кодом `azure_nsg_job_signature_missing`.
- Недействительная подпись задания исправления отклоняется с кодом `azure_nsg_job_signature_invalid`.
- Отсутствующий неизменяемый журнал аудита отклоняется с кодом `azure_nsg_audit_trail_missing`.
- Недействительный неизменяемый журнал аудита отклоняется с кодом `azure_nsg_audit_trail_invalid`.
- Обязательный хук SIEM без эндпоинта отклоняется с кодом `azure_nsg_siem_hook_required`.
- Неверный формат эндпоинта хука SIEM отклоняется с кодом `azure_nsg_siem_hook_invalid`.
- Повторно отправленный подписанный входящий запрос отклоняется с кодом `signature_replayed`.
- Устаревшая метка времени подписанного входящего запроса отклоняется с кодом `timestamp_out_of_window`.
- Метка времени подписанного входящего запроса со смещением в будущее отклоняется с кодом `timestamp_in_future`.

## Команда линии контроля качества

Запустите целевую линию проверки негативных сценариев:

```bash
bash tools/quality/cloud_pen_test_negative_scenarios_check.sh
```

Артефакты, создаваемые в `storage/tmp/release-quality/`:

- `cloud_pen_test_checklist.md`
- `cloud_pen_test_phpunit.log`

Эта линия должна оставаться fail-closed: любое отсутствие подтверждения сценария или непройденный тест должны приводить к сбою рабочего процесса качества релиза.
