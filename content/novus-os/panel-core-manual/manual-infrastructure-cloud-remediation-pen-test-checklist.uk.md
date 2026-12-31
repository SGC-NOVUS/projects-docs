---
id: panel-core-manual-infrastructure-cloud-remediation-pen-test-checklist
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: "Контрольний список пентесту для хмарного виправлення (Cloud Remediation)"
description: "Цей контрольний список визначає негативні сценарії з відмовою за замовчуванням (fail-closed) для шляху попереднього перегляду хмарного виправлення Azure."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_pen_test_checklist.md
managed_by: sync_private_docs
translation_status: translated
---
# Контрольний список пентесту для хмарного виправлення (Cloud Remediation)

Цей контрольний список визначає негативні сценарії з відмовою за замовчуванням (fail-closed) для шляху попереднього перегляду хмарного виправлення Azure.

## Сфера охоплення

- Контракти попереднього перегляду застосування/відкату для `/api/agents/network/cloud/remediate/*`
- Підписані завдання виправлення
- Цілісність незмінного журналу аудиту
- Політика хука експорту SIEM
- Захист від повтору та перевірка часового вікна для підписаного вхідного транспорту агента

## Обовʼязкові негативні сценарії

- Спроба некерованої зміни відхиляється з кодом `azure_nsg_unmanaged_rule_mutation_denied`.
- Постійний режим без токена схвалення відхиляється з кодом `azure_nsg_approval_token_required`.
- Постійний режим із невідповідним токеном схвалення відхиляється з кодом `azure_nsg_approval_token_invalid`.
- Невідповідність ключа ідемпотентності відхиляється з кодом `azure_nsg_idempotency_key_mismatch`.
- Відсутній підпис завдання виправлення відхиляється з кодом `azure_nsg_job_signature_missing`.
- Недійсний підпис завдання виправлення відхиляється з кодом `azure_nsg_job_signature_invalid`.
- Відсутній незмінний журнал аудиту відхиляється з кодом `azure_nsg_audit_trail_missing`.
- Недійсний незмінний журнал аудиту відхиляється з кодом `azure_nsg_audit_trail_invalid`.
- Обовʼязковий хук SIEM без ендпоінта відхиляється з кодом `azure_nsg_siem_hook_required`.
- Неправильний формат ендпоінта хука SIEM відхиляється з кодом `azure_nsg_siem_hook_invalid`.
- Повторно надісланий підписаний вхідний запит відхиляється з кодом `signature_replayed`.
- Застаріла мітка часу підписаного вхідного запиту відхиляється з кодом `timestamp_out_of_window`.
- Мітка часу підписаного вхідного запиту зі зміщенням у майбутнє відхиляється з кодом `timestamp_in_future`.

## Команда лінії контролю якості

Запустіть цільову лінію перевірки негативних сценаріїв:

```bash
bash tools/quality/cloud_pen_test_negative_scenarios_check.sh
```

Артефакти, створювані в `storage/tmp/release-quality/`:

- `cloud_pen_test_checklist.md`
- `cloud_pen_test_phpunit.log`

Ця лінія має залишатися fail-closed: будь-яка відсутність підтвердження сценарію або не пройдений тест повинні спричиняти збій робочого процесу якості релізу.
