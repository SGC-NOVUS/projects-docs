---
id: panel-core-docs-index
cluster: novus-os
category: panel-core-panel-core-general
order: 10
status: active
version: 0.12.1-dev
title: "Портал документації NOVUS-OS"
description: "Повна точка входу для кінцевих користувачів, операторів, адміністраторів, SRE, розробників та інтеграторів щодо NOVUS-OS Panel, NOVUS-ID, Agent, Installer і модулів."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/README.md
managed_by: sync_private_docs
---
# Документація NOVUS-OS

Ласкаво просимо до перекладу єдиного англомовного джерела істини (SSOT) для **NOVUS-OS `panel-core` (`0.12.1-dev`)** — площини керування (Control-Plane) на Go (`novus-panel` + `novus-id`) та вбудованого інтерфейсу на Vue 3.5 / Tailwind CSS 4.3.

В усіх прикладах використовуються нейтральні доменні заповнювачі (`panel.domain.com`, `id.domain.com`, `docs.domain.com`, `node1.domain.com`, `admin@domain.com`). Локалізації (`ru`, `uk`) генеруються через `projects-docs` і публікуються через `POST /api/docs`.

> **Базовий рівень сумісності:** `panel-core` `0.12.1-dev` · `agent-core` `v0.8.1-dev` · `installer` `v0.2.4-dev` · Go `1.27` (CI `1.27.5`) · PostgreSQL `18` · Node.js `26` (лише на етапі збірки).

## Оберіть свій маршрут

| Аудиторія | Рекомендована стартова точка |
| --- | --- |
| **Клієнт / кінцевий користувач (портал `account` і `viewer`)** | [Початок роботи](getting-started/README.md) → [Посібник користувача](user/index.md) → [Обліковий запис та автентифікація](user/account-and-auth.md) |
| **Оператор (`operator`, `server_admin`, `db_manager`)** | [Посібник користувача](user/index.md) → [Ролі та доступ](user/roles-and-access.md) → [Наскрізні сценарії](user/end-to-end-journeys.md) |
| **Адміністратор (`admin`, `global_admin`, `system_admin`)** | [Посібник з адміністрування](user/administration.md) → [Експлуатація та runbook](operators/README.md) |
| **SRE / DevOps** | [Архітектура](architecture/ARCHITECTURE.md) → [Експлуатація та runbook](operators/README.md) → [Довідник](reference/index.md) |
| **Розробник / інтегратор API** | [Швидкий старт](QUICK_START.md) → [Технічна архітектура](technical/README.md) → [API та автентифікація](api-reference/authentication.md) → [Контракт gRPC](api-reference/grpc_agent_contract.md) |
| **Шукаєте термін, помилку, порт або FAQ?** | [База знань A–Z](knowledge-base/index.md) |

## Повна карта документації

### Початок роботи та огляд
- [Початок роботи](getting-started/README.md) — перші кроки, передумови та чеклист після встановлення
- [Огляд архітектури](architecture/ARCHITECTURE.md) — Go Control-Plane, `novus-id`, `novus-agent`, PostgreSQL 18 та діаграми послідовності
- [Маніфест екосистеми](architecture/ECOSYSTEM_MANIFEST.md) — нормативні межі між `panel-core`, `agent-core`, `installer` і `modules`
- [Специфікація модулів](architecture/MODULE_SPECIFICATION.md) — Go-домени, Vue-модулі та контракти плагінів

### Посібник користувача (від клієнта до `system_admin`)
- [Індекс посібника користувача](user/index.md) — повний огляд інтерфейсу панелі (`AppShell.vue`, 5 груп, 4 теми, 3 локалі)
- [Обліковий запис, NOVUS•ID та автентифікація](user/account-and-auth.md) — вхід, Passkeys, TOTP, відновлення, сесії, власні застосунки OAuth2 (`0082`), API-ключі
- [Ролі, дозволи та контроль доступу](user/roles-and-access.md) — усі 7 попередньо заповнених ролей, успадкування, субкористувачі, політики OIM, step-up `423`
- [Огляд, моніторинг та IMS](user/overview-monitoring-ims.md) — дашборд, проби, цикли WAN, сповіщення, статус IMS і Service Desk
- [Інфраструктура: вузли, Docker і вебсайти](user/infrastructure-workflows.md) — вузли/прив'язка/`UpdateAgent`, інстанси/ігрові сервери/PTY, вебсайти/Nginx/SSL
- [Ресурси: бази даних, файли та резервні копії](user/resources-workflows.md) — PostgreSQL/MariaDB, VFS/Cloud/SFTP, плани резервного копіювання та Restore Drill
- [Система й адміністрування](user/administration.md) — користувачі, планувальник, налаштування (`sso_external`, гаряче перезавантаження, `enforce_panel_login`), безпека, термінал, брендинг
- [Наскрізні сценарії](user/end-to-end-journeys.md) — 4 повні практичні маршрути від чистого VPS до навчань з аварійного відновлення (DR)

### Експлуатація та SRE runbook
- [Посібник з експлуатації та індекс runbook](operators/README.md) — модульні runbook для Day-0/1/2/DR (розгортання, міграції, mTLS, SSO, ротація ключів, відновлення)

### Технічний довідник
- [Індекс довідника](reference/index.md) — головна карта всіх згенерованих і перевірених вручну технічних довідників
- [Довідник CLI (`novus-panel` і `novus-id`)](reference/cli.md) — усі прапорці й адміністративні підкоманди
- [Змінні середовища](reference/environment-variables.md) — повна конфігурація Go runtime для `novus-panel` і `novus-id`
- [Фонові воркери](reference/background-workers.md) — усі 14 обов'язкових і 2 умовні воркери
- [Схема та міграції PostgreSQL 18](reference/database-migrations.md) — `novus_os`, `novus_id`, `novus_sd`, `0001`–`0082`, функції `SECURITY DEFINER`
- [Фронтенд, теми та i18n](reference/frontend-and-i18n.md) — стек Vue 3.5, `themes.css` vs `themeCatalog.js`, `resources/locales/`, відкладені модулі
- [Публічна номенклатура та послідовності ID](reference/nomenclature.md) — дворівневий UUIDv7 і монотонні лічильники `NID`/`NOD`/`NGP`/`SVC`/`WEB`/`TRX`/`TCK`/`AUD` (`0015`–`0018`)
- [Контракт автентифікації та OIDC](api-reference/authentication.md) — сесії, API-ключі, Passkeys, TOTP, зовнішній і власний OIDC, застосунки OAuth2 із самообслуговуванням
- [gRPC-контракт агента](api-reference/grpc_agent_contract.md) — 5 сервісів, HMAC/mTLS, статус `NovusFileSystem`
- [Огляд REST API](api-reference/rest_endpoints.md) і [приклади інтеграції](api-reference/integration_examples.md)
- [OpenAPI 3.1](api-reference/openapi_3.1.yaml) та [AsyncAPI WebSocket](api/asyncapi.ws.yaml)

### База знань A–Z
- [Індекс бази знань](knowledge-base/index.md) — точка входу до повної бази знань A–Z
- [Глосарій (A–Z)](knowledge-base/glossary.md) — усі терміни платформи з прив'язкою до коду
- [Зведені матриці](knowledge-base/matrices.md) — порти, шляхи, systemd-юніти, користувачі, сумісність версій, дозволи
- [Усунення несправностей і реєстр кодів помилок](TROUBLESHOOTING.md) — реальні коди помилок, симптоми та кроки відновлення
- [FAQ](knowledge-base/faq.md) — часті запитання, згруповані за ролями
- [Відомі обмеження та статус функцій](knowledge-base/known-limitations.md) — актуальний реєстр відкладених, заглушених і перехідних компонентів

### Безпека, розробники та правова інформація
- [Посібник із посилення захисту](security/hardening_guide.md) і [захист даних](security/db_id_data_protection.md)
- [Технічна архітектура](technical/README.md), [Швидкий старт](QUICK_START.md), [Участь у розробці](CONTRIBUTING.md)
- [ADR](adr/README.md) і `legal/` (примітка: файли `legal/*.md` наразі є заглушками та очікують на юридичну перевірку)

> **Закрита внутрішня документація:** датовані аудити, докази Go-міграції фаз 2/3, пакети перемикання (cutover) та журнали тестів R5 зберігаються у `docs/dev/` і `docs/dev/archive/` та виключені з публічного експорту.
