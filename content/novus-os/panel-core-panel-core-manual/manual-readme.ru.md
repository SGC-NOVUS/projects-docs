---
id: panel-core-manual-readme
cluster: novus-os
category: panel-core-panel-core-manual
order: 5
status: active
version: 0.12.1-dev
title: Указатель руководств и закреплённые в CI операционные инструкции
description: Навигационный указатель на каноническое руководство пользователя (docs/user/), закреплённые в CI инструкции по восстановлению облачной среды, databases.md и novus_id.md.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/README.md
managed_by: sync_private_docs
---
# Указатель руководств

Полное и актуальное англоязычное **Руководство пользователя**, охватывающее каждый активный экран, вкладку, модальное окно, поле, правило валидации, роль, разрешение и рабочий процесс, находится в каталоге **[`docs/user/`](../user/index.md)**:

- [Указатель руководства пользователя и структура оболочки](../user/index.md)
- [Учётная запись, NOVUS•ID и аутентификация](../user/account-and-auth.md)
- [Роли, разрешения и контроль доступа (все 53 начальных ключа)](../user/roles-and-access.md)
- [Обзор, мониторинг и IMS](../user/overview-monitoring-ims.md)
- [Инфраструктура: узлы, Docker и веб-сайты](../user/infrastructure-workflows.md)
- [Ресурсы: базы данных, файлы и резервные копии](../user/resources-workflows.md)
- [Система и администрирование](../user/administration.md)
- [Сквозные сценарии работы](../user/end-to-end-journeys.md)

## Сохранённые справочники и закреплённые в CI руководства

Следующие файлы остаются по своим каноническим путям `docs/manual/`, поскольку скрипты контроля качества и рабочие процессы репозитория проверяют их напрямую:

- [Операционная сводка по базам данных](resources/databases.md) *(проверяется `docs_contract_coverage_check.mjs`)*
- [Операционная сводка по NOVUS•ID](system/novus_id.md) *(проверяется `docs_contract_coverage_check.mjs`)*
- [Матрица версионирования облачных контрактов](infrastructure/cloud_contract_versioning_matrix.md) *(проверяется `release-quality.yml`)*
- [Руководство оператора по соответствию требованиям при восстановлении облачной среды](infrastructure/cloud_remediation_operator_compliance_runbook.md)
- [Сценарий работы с бюджетом ошибок при восстановлении облачной среды](infrastructure/cloud_remediation_error_budget_playbook.md)
- [Контрольный список тестирования на проникновение при восстановлении облачной среды](infrastructure/cloud_remediation_pen_test_checklist.md)
- [Шаблон постмортема при восстановлении облачной среды](infrastructure/cloud_remediation_postmortem_template.md)
- [Конвейер SLI при восстановлении облачной среды](infrastructure/cloud_remediation_sli_pipeline.md)
- [Подтверждения окон SLO при восстановлении облачной среды](infrastructure/cloud_remediation_slo_windows_evidence.md)
- [Передача в стабильную эксплуатацию при восстановлении облачной среды](infrastructure/cloud_remediation_steady_state_handover.md)

## Внешние спецификации модулей

Документация по отдельным модулям, перечни файлов и извлечённые срезы OpenAPI 3.1 находятся в `SGC-NOVUS/modules` (`modules/<slug>/docs/`).

> **Историческое примечание:** Устаревшие страницы руководства эпохи PHP/на русском языке перенесены в архив `docs/dev/archive/manual-legacy-2026-12/`.
