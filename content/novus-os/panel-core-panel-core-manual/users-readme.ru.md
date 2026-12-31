---
id: panel-core-users-readme
cluster: novus-os
category: panel-core-panel-core-manual
order: 5
status: active
version: 0.12.1-dev
title: 'Сводка портала конечного пользователя'
description: 'Краткая точка входа для конечных пользователей NOVUS-OS с перенаправлением на полное многоролевое руководство пользователя.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/users/README.md
managed_by: sync_private_docs
---
# Точка входа в руководство конечного пользователя

*(Предыдущая краткая русская сводка заархивирована в `docs/dev/archive/ru-snapshots/users_README_ru.md`.)*

Полное пораздельное **Руководство пользователя NOVUS-OS** (охватывающее клиентов на `https://panel.domain.com/account` / `https://id.domain.com`, а также роли `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin` и `system_admin`) размещено в [`docs/user/`](../user/index.md):

- [Оглавление руководства пользователя и обзор интерфейса](../user/index.md)
- [Учётная запись, NOVUS•ID и аутентификация](../user/account-and-auth.md)
- [Роли, права и контроль доступа](../user/roles-and-access.md)
- [Обзор, мониторинг и IMS](../user/overview-monitoring-ims.md)
- [Инфраструктура: узлы, Docker и веб-сайты](../user/infrastructure-workflows.md)
- [Ресурсы: базы данных, файлы и резервные копии](../user/resources-workflows.md)
- [Система и администрирование](../user/administration.md)
- [Сквозные сценарии работы](../user/end-to-end-journeys.md)

> **Отложенные модули v1.1:** Loader Studio, Telegram Bots и редактор матриц (Matrices) намеренно недоступны в активной среде выполнения Go до выпуска их серверных компонентов Go в версии v1.1.
