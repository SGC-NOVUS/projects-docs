---
id: panel-core-manual-infrastructure-cloud-remediation-sli-pipeline
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Конвеєр SLI для відновлення хмарної інфраструктури
description: Цей посібник визначає публікацію показників SLI етапу Phase-6 для керування
  релізами відновлення хмарної інфраструктури.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_sli_pipeline.md
managed_by: sync_private_docs
---
# Конвеєр SLI для відновлення хмарної інфраструктури

Цей посібник визначає публікацію показників SLI етапу Phase-6 для керування релізами відновлення хмарної інфраструктури.

## Призначення

Публікувати детермінований знімок SLI під час кожного запуску Release Quality і блокувати рішення про випуск за відсутності доказів SLI.

## Публіковані метрики SLI

- `remediation_success_rate`
- `mttr_connectivity_restore_minutes`
- `rollback_success_rate`
- `false_open_rate`

## Періодичність

- Тригер: кожне виконання робочого процесу Release Quality.
- Префікс артефактів: `release-cloud-sli-`.
- Вихідний файл зведення: `storage/tmp/release-quality/cloud_sli_pipeline_summary.md`.
- Вихідний файл JSON: `storage/tmp/release-quality/cloud_sli_pipeline.json`.

## Виконання

Запустіть локально з кореня репозиторію:

```bash
bash tools/quality/cloud_sli_pipeline_check.sh \
  storage/tmp/release-quality/cloud_sli_pipeline_summary.md \
  storage/tmp/release-quality/cloud_sli_pipeline.json \
  storage/tmp/release-quality/cloud_sli_pipeline_phpunit.log \
  storage/tmp/release-quality/cloud_sli_pipeline_rollback_phpunit.log
```

## Умови відмовобезпечного режиму (Fail-Closed)

Перевірка повертає ненульовий код і блокує гілку релізу в разі невиконання будь-якої з наведених умов:

- Виявлено розходження таксономії відмовобезпечного режиму хмарного середовища виконання.
- Виявлено розходження сигнатури відкату або незмінної таксономії аудиту.
- Робочий процес Release Quality не підключає шляхи публікації хмарних SLI.
- Огляд якості (Quality Overview) не відстежує сигнал артефактів хмарних SLI.
- Цільовий набір тестів PHPUnit для відновлення хмарної інфраструктури зазнав невдачі.
- Набір тестів PHPUnit, спрямований на відкат, зазнав невдачі.
- Не пройдено поріг цільового значення MTTR (типова ціль повинна бути <= 30 хвилин).

## Цільове значення MTTR

- Змінна середовища: `CLOUD_REMEDIATION_MTTR_TARGET_MINUTES`.
- Значення за замовчуванням: `15`.
- Правило перевірки: цільове значення має бути цілим числом і <= 30.

## Інтеграція з контрольними точками релізу

- Release Quality завантажує артефакти `release-cloud-sli-*`.
- Release Quality завантажує артефакти `release-slo-window-*` для кожного завершеного вікна публікації SLI.
- Release Quality перевіряє та завантажує артефакт `release-slo-windows-evidence-*` із `docs/manual/infrastructure/cloud_remediation_slo_windows_evidence.md`.
- Quality Overview позначає реліз як NO-GO, якщо сигнал хмарних SLI відсутній.
- Quality Overview позначає реліз як NO-GO, якщо не виконано два послідовні успішні вікна з доказами `release-slo-window-*`.
