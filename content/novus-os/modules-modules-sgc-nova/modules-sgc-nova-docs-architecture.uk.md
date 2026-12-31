---
id: module-sgc-nova-architecture
cluster: novus-os
category: modules-modules-sgc-nova
order: 30
status: transitional
version: 1.1.1
title: "Асистент SGC N.O.V.A — архітектура"
description: "Належність до Go Control-Plane, шлях виконання агента, межі даних та примітки щодо середовища виконання для модуля sgc-nova."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/architecture.md
managed_by: sync_private_docs
---
# Асистент SGC N.O.V.A — архітектура

> **Статус:** Перехідний (активний Go HTTPS-проксі · застарілі PHP-прошарки непрацездатні) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа належності

- **Control-Plane (`panel-core`):** `internal/domains/runtime/delivery/http/phase13_handlers.go` (2 маршрути: `POST /api/v1/ai/nova/chat`, `POST /api/v1/ai/nova/gateway/chat`)
- **Застарілий маніфест PHP-плагіна (`modules/sgc-nova/module.json`):** оголошує провайдер `Novus\Modules\SgcNova\Providers\SgcNovaServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; чинне середовище виконання працює суворо на Go (`novus-panel` / `novus-id`).
- **Слот інтерфейсу:** Віджет (`id: sgc-nova-assistant`, `icon: sparkles`)
- **Залежності:** `novus-id` (>=1.0.0)

## Примітки щодо архітектури часу виконання

- Обидва маршрути `POST /api/v1/ai/nova/chat` і `POST /api/v1/ai/nova/gateway/chat` делегують обробку функції `handleNovaChat` у `phase13_handlers.go`.
- Застосовується валідація SSRF та безпечна відмова (fail-closed) з HTTP `503 nova_not_configured`, якщо `ai.nova_endpoint` або `ai.nova_api_key` не задано.
- Підтримка потокового передавання/SSE та окремий Go-пакет `internal/domains/nova` поки відсутні.
- У каталозі `modules/modules/sgc-nova/src/Backend/Modules/Nova/` три PHP-файли (`AssistantController.php`, `AzureAssistantService.php`, `NovaRuntimeSecretsService.php`) містять **непрацездатні директиви самопідключення** (`require_once`, що вказують на власний шлях), а `NovaWidget.vue` продубльовано у `Copilot/` і `Nova/`.

## Змінні середовища, що впливають на модуль

- `GEMINI_API_KEY`
- `GEMINI_MODEL`
- `OPENAI_API_KEY`
- `OPENAI_BASE_URL`
- `OPENAI_MODEL`

## Склад дерева вихідного коду (`modules/sgc-nova/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 16 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 2 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься у `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматичних тестів у цьому репозиторії модуля |

## Відомі обмеження

- Перехідний стан: 3 непрацездатні PHP-прошарки із самопідключенням у `src/Backend/Modules/Nova/` та дублікат `NovaWidget.vue` (`Copilot/` проти `Nova/`).
- Розбіжність версій: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`) і `releases/sgc-nova/1.1.1/` (підписаний `.sig.json` наявний; осиротілий каталог `1.0.1/` видалено).
- Дозволи використовують синтаксис із двокрапкою (`ai:chat:invoke`, `docs:catalog:read`).
