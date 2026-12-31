---
id: panel-core-docs-index
cluster: novus-os
category: panel-core-panel-core-general
order: 10
status: active
version: 0.12.1-dev
title: "Портал документации NOVUS-OS"
description: "Единая точка входа для конечных пользователей, операторов, администраторов, SRE, разработчиков и интеграторов по NOVUS-OS Panel, NOVUS-ID, Agent, Installer и модулям."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/README.md
managed_by: sync_private_docs
---
# Документация NOVUS-OS

Добро пожаловать в перевод единого англоязычного источника истины (SSOT) для **NOVUS-OS `panel-core` (`0.12.1-dev`)** — плоскости управления (Control-Plane) на Go (`novus-panel` + `novus-id`) и встроенного интерфейса на Vue 3.5 / Tailwind CSS 4.3.

Во всех примерах используются нейтральные доменные заполнители (`panel.domain.com`, `id.domain.com`, `docs.domain.com`, `node1.domain.com`, `admin@domain.com`). Локализации (`ru`, `uk`) формируются через `projects-docs` и публикуются с помощью `POST /api/docs`.

> **Базовый уровень совместимости:** `panel-core` `0.12.1-dev` · `agent-core` `v0.8.1-dev` · `installer` `v0.2.4-dev` · Go `1.27` (CI `1.27.5`) · PostgreSQL `18` · Node.js `26` (только на этапе сборки).

## Выберите свой маршрут

| Аудитория | Рекомендуемая отправная точка |
| --- | --- |
| **Клиент / конечный пользователь (портал `account` и `viewer`)** | [Начало работы](getting-started/README.md) → [Руководство пользователя](user/index.md) → [Учётная запись и аутентификация](user/account-and-auth.md) |
| **Оператор (`operator`, `server_admin`, `db_manager`)** | [Руководство пользователя](user/index.md) → [Роли и доступ](user/roles-and-access.md) → [Сквозные сценарии](user/end-to-end-journeys.md) |
| **Администратор (`admin`, `global_admin`, `system_admin`)** | [Руководство по администрированию](user/administration.md) → [Эксплуатация и runbook](operators/README.md) |
| **SRE / DevOps** | [Архитектура](architecture/ARCHITECTURE.md) → [Эксплуатация и runbook](operators/README.md) → [Справочник](reference/index.md) |
| **Разработчик / интегратор API** | [Быстрый старт](QUICK_START.md) → [Техническая архитектура](technical/README.md) → [API и аутентификация](api-reference/authentication.md) → [Контракт gRPC](api-reference/grpc_agent_contract.md) |
| **Ищете термин, ошибку, порт или FAQ?** | [База знаний A–Z](knowledge-base/index.md) |

## Полная карта документации

### Начало работы и обзор
- [Начало работы](getting-started/README.md) — первые шаги, предварительные требования и чек-лист после установки
- [Обзор архитектуры](architecture/ARCHITECTURE.md) — Go Control-Plane, `novus-id`, `novus-agent`, PostgreSQL 18 и диаграммы последовательности
- [Манифест экосистемы](architecture/ECOSYSTEM_MANIFEST.md) — нормативные границы между `panel-core`, `agent-core`, `installer` и `modules`
- [Спецификация модулей](architecture/MODULE_SPECIFICATION.md) — Go-домены, Vue-модули и контракты плагинов

### Руководство пользователя (от клиента до `system_admin`)
- [Индекс руководства пользователя](user/index.md) — полный обзор интерфейса панели (`AppShell.vue`, 5 групп, 4 темы, 3 локали)
- [Учётная запись, NOVUS•ID и аутентификация](user/account-and-auth.md) — вход, Passkeys, TOTP, восстановление, сессии, собственные приложения OAuth2 (`0082`), API-ключи
- [Роли, разрешения и контроль доступа](user/roles-and-access.md) — все 7 предустановленных ролей, наследование, субпользователи, политики OIM, step-up `423`
- [Обзор, мониторинг и IMS](user/overview-monitoring-ims.md) — дашборд, пробы, циклы WAN, оповещения, статус IMS и Service Desk
- [Инфраструктура: узлы, Docker и веб-сайты](user/infrastructure-workflows.md) — узлы/привязка/`UpdateAgent`, инстансы/игровые серверы/PTY, веб-сайты/Nginx/SSL
- [Ресурсы: базы данных, файлы и резервные копии](user/resources-workflows.md) — PostgreSQL/MariaDB, VFS/Cloud/SFTP, планы резервного копирования и Restore Drill
- [Система и администрирование](user/administration.md) — пользователи, планировщик, настройки (`sso_external`, горячая перезагрузка, `enforce_panel_login`), безопасность, терминал, брендинг
- [Сквозные сценарии](user/end-to-end-journeys.md) — 4 полных практических сценария от чистого VPS до учений по аварийному восстановлению (DR)

### Эксплуатация и SRE runbook
- [Руководство по эксплуатации и индекс runbook](operators/README.md) — модульные runbook для Day-0/1/2/DR (развёртывание, миграции, mTLS, SSO, ротация ключей, восстановление)

### Технический справочник
- [Индекс справочника](reference/index.md) — главная карта всех сгенерированных и проверенных вручную технических справочников
- [Справочник CLI (`novus-panel` и `novus-id`)](reference/cli.md) — все флаги и административные подкоманды
- [Переменные окружения](reference/environment-variables.md) — полная конфигурация Go runtime для `novus-panel` и `novus-id`
- [Фоновые воркеры](reference/background-workers.md) — все 14 обязательных и 2 условных воркера
- [Схема и миграции PostgreSQL 18](reference/database-migrations.md) — `novus_os`, `novus_id`, `novus_sd`, `0001`–`0082`, функции `SECURITY DEFINER`
- [Фронтенд, темы и i18n](reference/frontend-and-i18n.md) — стек Vue 3.5, `themes.css` vs `themeCatalog.js`, `resources/locales/`, отложенные модули
- [Публичная номенклатура и последовательности ID](reference/nomenclature.md) — двухуровневый UUIDv7 и монотонные счётчики `NID`/`NOD`/`NGP`/`SVC`/`WEB`/`TRX`/`TCK`/`AUD` (`0015`–`0018`)
- [Контракт аутентификации и OIDC](api-reference/authentication.md) — сессии, API-ключи, Passkeys, TOTP, внешний и собственный OIDC, самостоятельные приложения OAuth2
- [gRPC-контракт агента](api-reference/grpc_agent_contract.md) — 5 сервисов, HMAC/mTLS, статус `NovusFileSystem`
- [Обзор REST API](api-reference/rest_endpoints.md) и [примеры интеграции](api-reference/integration_examples.md)
- [OpenAPI 3.1](api-reference/openapi_3.1.yaml) и [AsyncAPI WebSocket](api/asyncapi.ws.yaml)

### База знаний A–Z
- [Индекс базы знаний](knowledge-base/index.md) — точка входа в полную базу знаний A–Z
- [Глоссарий (A–Z)](knowledge-base/glossary.md) — все термины платформы с привязкой к коду
- [Сводные матрицы](knowledge-base/matrices.md) — порты, пути, systemd-юниты, пользователи, совместимость версий, разрешения
- [Устранение неполадок и реестр кодов ошибок](TROUBLESHOOTING.md) — реальные коды ошибок, симптомы и шаги восстановления
- [FAQ](knowledge-base/faq.md) — часто задаваемые вопросы, сгруппированные по ролям
- [Известные ограничения и статус функций](knowledge-base/known-limitations.md) — актуальный реестр отложенных, заглушенных и переходных компонентов

### Безопасность, разработчики и правовая информация
- [Руководство по усилению защиты](security/hardening_guide.md) и [защита данных](security/db_id_data_protection.md)
- [Техническая архитектура](technical/README.md), [Быстрый старт](QUICK_START.md), [Участие в разработке](CONTRIBUTING.md)
- [ADR](adr/README.md) и `legal/` (примечание: файлы `legal/*.md` в настоящее время являются заглушками и ожидают юридической проверки)

> **Закрытая внутренняя документация:** датированные аудиты, подтверждения Go-миграции фаз 2/3, пакеты переключения (cutover) и журналы тестов R5 хранятся в `docs/dev/` и `docs/dev/archive/` и исключены из публичного экспорта.
