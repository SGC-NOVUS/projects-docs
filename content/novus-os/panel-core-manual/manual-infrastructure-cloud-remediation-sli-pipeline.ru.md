---
id: panel-core-manual-infrastructure-cloud-remediation-sli-pipeline
cluster: novus-os
category: panel-core-manual
order: 100
status: active
version: 0.12.1-dev
title: Конвейер SLI для восстановления облачной инфраструктуры
description: Этот регламент определяет публикацию показателей SLI этапа Phase-6 для
  управления релизами восстановления облачной инфраструктуры.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/infrastructure/cloud_remediation_sli_pipeline.md
managed_by: sync_private_docs
---
# Конвейер SLI для восстановления облачной инфраструктуры

Этот регламент определяет публикацию показателей SLI этапа Phase-6 для управления релизами восстановления облачной инфраструктуры.

## Назначение

Публиковать детерминированный снимок SLI при каждом запуске Release Quality и блокировать решения о выпуске, если подтверждения SLI отсутствуют.

## Публикуемые метрики SLI

- `remediation_success_rate`
- `mttr_connectivity_restore_minutes`
- `rollback_success_rate`
- `false_open_rate`

## Периодичность

- Триггер: каждое выполнение рабочего процесса Release Quality.
- Префикс артефактов: `release-cloud-sli-`.
- Выходной файл сводки: `storage/tmp/release-quality/cloud_sli_pipeline_summary.md`.
- Выходной файл JSON: `storage/tmp/release-quality/cloud_sli_pipeline.json`.

## Выполнение

Запустите локально из корня репозитория:

```bash
bash tools/quality/cloud_sli_pipeline_check.sh \
  storage/tmp/release-quality/cloud_sli_pipeline_summary.md \
  storage/tmp/release-quality/cloud_sli_pipeline.json \
  storage/tmp/release-quality/cloud_sli_pipeline_phpunit.log \
  storage/tmp/release-quality/cloud_sli_pipeline_rollback_phpunit.log
```

## Условия безопасного отказа (Fail-Closed)

Проверка возвращает ненулевой код и блокирует поток релиза, если не выполняется любое из следующих условий:

- Обнаружено расхождение таксономии безопасного отказа облачной среды выполнения.
- Обнаружено расхождение сигнатуры отката или неизменяемой таксономии аудита.
- Рабочий процесс Release Quality не подключает пути публикации облачных SLI.
- Обзор качества (Quality Overview) не отслеживает сигнал артефактов облачных SLI.
- Целевая линия PHPUnit по восстановлению облачной инфраструктуры завершилась сбоем.
- Линия PHPUnit, проверяющая откат, завершилась сбоем.
- Не пройдена проверка целевого значения MTTR (цель по умолчанию должна быть <= 30 минут).

## Целевое значение MTTR

- Переменная окружения: `CLOUD_REMEDIATION_MTTR_TARGET_MINUTES`.
- Значение по умолчанию: `15`.
- Правило проверки: целевое значение должно быть целым числом и <= 30.

## Интеграция с воротами релиза

- Release Quality загружает артефакты `release-cloud-sli-*`.
- Release Quality загружает артефакты `release-slo-window-*` для каждого завершённого окна публикации SLI.
- Release Quality проверяет и загружает артефакт `release-slo-windows-evidence-*` из `docs/manual/infrastructure/cloud_remediation_slo_windows_evidence.md`.
- Quality Overview помечает релиз как NO-GO, если сигнал облачных SLI отсутствует.
- Quality Overview помечает релиз как NO-GO, если не выполнены два последовательных успешных окна с подтверждениями `release-slo-window-*`.
