---
id: panel-core-operators-index
cluster: novus-os
category: panel-core-panel-core-operators
order: 1
status: active
version: 0.12.1-dev
title: Посібник оператора та бібліотека операційних інструкцій
description: Модульні інструкції Day-0, Day-1, Day-2, безпеки/ротації та аварійного відновлення для експлуатації NOVUS-OS (Go) у промисловому середовищі.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/README.md
managed_by: sync_private_docs
---
# Посібник оператора та бібліотека операційних інструкцій

Цей каталог розділяє завдання промислової експлуатації на тематичні повторювані інструкції (runbooks), оформлені в єдиному форматі: **Попередні вимоги → Ризики → Процедура → Перевірка → Відкат**.

*(Історичний монолітний російськомовний журнал переходу PHP→Go заархівовано у `docs/dev/archive/ru-snapshots/operators_README_ru.md`.)*

## Покажчик інструкцій

| Етап життєвого циклу | Інструкція | Призначення |
| --- | --- | --- |
| **Day-0 / Day-1** | [Розгортання та служби](deployment-and-services.md) | Юніти systemd, шаблони Nginx, режим лише з PostgreSQL, перевірка працездатності |
| **Day-1** | [SSO, зовнішній OIDC і TLS для NOVUS•ID](sso-and-novus-id.md) | Динамічне гаряче перезавантаження `sso_external`, `enforce_panel_login`, `?local=1`, налаштування TLS/Nginx для NOVUS•ID в один клік |
| **Day-2** | [Спаровування агентів, mTLS та оновлення](nodes-and-agent-updates.md) | Додавання віддалених вузлів, mTLS CA, `seal-node-grpc-secrets`, перевірка релізів GitHub і `UpdateAgent` |
| **Day-2** | [Міграції БД, резервне копіювання та DR](databases-and-dr.md) | `migrate-postgres.sh`, дублікат `0024_`, перевірки Restore Drill, резервне копіювання секретів поза хостом, відновлення |
| **Безпека** | [Ротація ключів, сертифікатів і JWKS](key-and-cert-rotation.md) | Ротація `master.sealed`, `node.kek`, `active.pem`/JWKS, сертифікатів mTLS і секретів OAuth2 |
| **Інциденти** | [Сценарії відновлення хмарного середовища](../manual/infrastructure/cloud_remediation_operator_compliance_runbook.md) | SLI/SLO, бюджети помилок, контрольний список тестування на проникнення та шаблони постмортемів |

Прапорці CLI та змінні середовища, згадані в цих інструкціях, описано в [Довіднику CLI](../reference/cli.md) та [Змінних середовища](../reference/environment-variables.md).
