---
id: panel-core-manual-readme
cluster: novus-os
category: panel-core-panel-core-manual
order: 5
status: active
version: 0.12.1-dev
title: Покажчик посібників і закріплені в CI операційні інструкції
description: Навігаційний покажчик на канонічний посібник користувача (docs/user/), закріплені в CI інструкції з відновлення хмарного середовища, databases.md та novus_id.md.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/README.md
managed_by: sync_private_docs
---
# Покажчик посібників

Повний та актуальний англомовний **Посібник користувача**, який охоплює кожен активний екран, вкладку, модальне вікно, поле, правило валідації, роль, дозвіл і робочий процес, міститься в каталозі **[`docs/user/`](../user/index.md)**:

- [Покажчик посібника користувача та структура оболонки](../user/index.md)
- [Обліковий запис, NOVUS•ID та автентифікація](../user/account-and-auth.md)
- [Ролі, дозволи та контроль доступу (усі 53 початкові ключі)](../user/roles-and-access.md)
- [Огляд, моніторинг та IMS](../user/overview-monitoring-ims.md)
- [Інфраструктура: вузли, Docker і вебсайти](../user/infrastructure-workflows.md)
- [Ресурси: бази даних, файли та резервні копії](../user/resources-workflows.md)
- [Система та адміністрування](../user/administration.md)
- [Наскрізні сценарії роботи](../user/end-to-end-journeys.md)

## Збережені довідники та закріплені в CI посібники

Наведені нижче файли залишаються за своїми канонічними шляхами `docs/manual/`, оскільки скрипти контролю якості та робочі процеси репозиторію перевіряють їх безпосередньо:

- [Операційне зведення щодо баз даних](resources/databases.md) *(перевіряється `docs_contract_coverage_check.mjs`)*
- [Операційне зведення щодо NOVUS•ID](system/novus_id.md) *(перевіряється `docs_contract_coverage_check.mjs`)*
- [Матриця версіонування хмарних контрактів](infrastructure/cloud_contract_versioning_matrix.md) *(перевіряється `release-quality.yml`)*
- [Інструкція оператора з відповідності вимогам під час відновлення хмарного середовища](infrastructure/cloud_remediation_operator_compliance_runbook.md)
- [Сценарій роботи з бюджетом помилок під час відновлення хмарного середовища](infrastructure/cloud_remediation_error_budget_playbook.md)
- [Контрольний список тестування на проникнення під час відновлення хмарного середовища](infrastructure/cloud_remediation_pen_test_checklist.md)
- [Шаблон постмортему під час відновлення хмарного середовища](infrastructure/cloud_remediation_postmortem_template.md)
- [Конвеєр SLI під час відновлення хмарного середовища](infrastructure/cloud_remediation_sli_pipeline.md)
- [Підтвердження вікон SLO під час відновлення хмарного середовища](infrastructure/cloud_remediation_slo_windows_evidence.md)
- [Передача у стабільну експлуатацію під час відновлення хмарного середовища](infrastructure/cloud_remediation_steady_state_handover.md)

## Зовнішні специфікації модулів

Документація щодо окремих модулів, переліки файлів і витягнуті зрізи OpenAPI 3.1 розміщуються в `SGC-NOVUS/modules` (`modules/<slug>/docs/`).

> **Історична примітка:** Застарілі сторінки посібника епохи PHP/російською мовою перенесено до архіву `docs/dev/archive/manual-legacy-2026-12/`.
