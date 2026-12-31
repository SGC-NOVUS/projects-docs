---
id: module-sgc-nova-architecture
cluster: novus-os
category: modules-modules-sgc-nova
order: 30
status: transitional
version: 1.1.1
title: "Ассистент SGC N.O.V.A — архитектура"
description: "Владение на уровне Go Control-Plane, путь выполнения агента, границы данных и примечания по среде выполнения для модуля sgc-nova."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/architecture.md
managed_by: sync_private_docs
---
# Ассистент SGC N.O.V.A — архитектура

> **Статус:** Переходный (активный Go HTTPS-прокси · устаревшие PHP-прослойки неработоспособны) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница владения

- **Control-Plane (`panel-core`):** `internal/domains/runtime/delivery/http/phase13_handlers.go` (2 маршрута: `POST /api/v1/ai/nova/chat`, `POST /api/v1/ai/nova/gateway/chat`)
- **Устаревший манифест PHP-плагина (`modules/sgc-nova/module.json`):** объявляет провайдер `Novus\Modules\SgcNova\Providers\SgcNovaServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; актуальная среда выполнения работает строго на Go (`novus-panel` / `novus-id`).
- **Слот интерфейса:** Виджет (`id: sgc-nova-assistant`, `icon: sparkles`)
- **Зависимости:** `novus-id` (>=1.0.0)

## Примечания по архитектуре времени выполнения

- Оба маршрута `POST /api/v1/ai/nova/chat` и `POST /api/v1/ai/nova/gateway/chat` делегируют обработку функции `handleNovaChat` в `phase13_handlers.go`.
- Применяется валидация SSRF и безопасный отказ (fail-closed) с HTTP `503 nova_not_configured`, если `ai.nova_endpoint` или `ai.nova_api_key` не заданы.
- Поддержка потоковой передачи/SSE и выделенный Go-пакет `internal/domains/nova` пока отсутствуют.
- В каталоге `modules/modules/sgc-nova/src/Backend/Modules/Nova/` три PHP-файла (`AssistantController.php`, `AzureAssistantService.php`, `NovaRuntimeSecretsService.php`) содержат **неработоспособные директивы самовключения** (`require_once`, указывающие на собственный путь), а `NovaWidget.vue` продублирован в `Copilot/` и `Nova/`.

## Переменные окружения, влияющие на модуль

- `GEMINI_API_KEY`
- `GEMINI_MODEL`
- `OPENAI_API_KEY`
- `OPENAI_BASE_URL`
- `OPENAI_MODEL`

## Состав дерева исходного кода (`modules/sgc-nova/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 16 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 2 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в данном репозитории модуля |

## Известные ограничения

- Переходное состояние: 3 неработоспособные PHP-прослойки с самовключением в `src/Backend/Modules/Nova/` и дубликат `NovaWidget.vue` (`Copilot/` против `Nova/`).
- Расхождение версий: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`) и `releases/sgc-nova/1.1.1/` (подписанный `.sig.json` присутствует; осиротевший каталог `1.0.1/` удалён).
- Разрешения используют синтаксис с двоеточием (`ai:chat:invoke`, `docs:catalog:read`).
