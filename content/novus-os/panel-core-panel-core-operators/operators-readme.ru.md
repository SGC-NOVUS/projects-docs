---
id: panel-core-operators-index
cluster: novus-os
category: panel-core-panel-core-operators
order: 1
status: active
version: 0.12.1-dev
title: Руководство оператора и библиотека операционных инструкций
description: Модульные инструкции Day-0, Day-1, Day-2, безопасности/ротации и аварийного восстановления для эксплуатации NOVUS-OS (Go) в промышленной среде.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/README.md
managed_by: sync_private_docs
---
# Руководство оператора и библиотека операционных инструкций

Этот каталог разделяет задачи промышленной эксплуатации на тематические повторяемые инструкции (runbooks), оформленные в едином формате: **Предварительные требования → Риски → Процедура → Проверка → Откат**.

*(Исторический монолитный русскоязычный журнал перехода PHP→Go заархивирован в `docs/dev/archive/ru-snapshots/operators_README_ru.md`.)*

## Указатель инструкций

| Этап жизненного цикла | Инструкция | Назначение |
| --- | --- | --- |
| **Day-0 / Day-1** | [Развёртывание и службы](deployment-and-services.md) | Юниты systemd, шаблоны Nginx, режим только с PostgreSQL, проверка работоспособности |
| **Day-1** | [SSO, внешний OIDC и TLS для NOVUS•ID](sso-and-novus-id.md) | Динамическая горячая перезагрузка `sso_external`, `enforce_panel_login`, `?local=1`, настройка TLS/Nginx для NOVUS•ID в один клик |
| **Day-2** | [Сопряжение агентов, mTLS и обновления](nodes-and-agent-updates.md) | Добавление удалённых узлов, mTLS CA, `seal-node-grpc-secrets`, проверка релизов GitHub и `UpdateAgent` |
| **Day-2** | [Миграции БД, резервное копирование и DR](databases-and-dr.md) | `migrate-postgres.sh`, дубликат `0024_`, проверки Restore Drill, резервное копирование секретов вне хоста, восстановление |
| **Безопасность** | [Ротация ключей, сертификатов и JWKS](key-and-cert-rotation.md) | Ротация `master.sealed`, `node.kek`, `active.pem`/JWKS, сертификатов mTLS и секретов OAuth2 |
| **Инциденты** | [Сценарии восстановления облачной среды](../manual/infrastructure/cloud_remediation_operator_compliance_runbook.md) | SLI/SLO, бюджеты ошибок, контрольный список тестирования на проникновение и шаблоны постмортемов |

Флаги CLI и переменные среды, упоминаемые в этих инструкциях, описаны в [Справочнике CLI](../reference/cli.md) и [Переменных среды](../reference/environment-variables.md).
