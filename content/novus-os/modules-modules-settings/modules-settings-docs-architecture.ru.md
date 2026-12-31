---
id: module-settings-architecture
cluster: novus-os
category: modules-modules-settings
order: 30
status: active
version: 1.1.0
title: Настройки платформы, брендинг, номенклатура и интеграции — архитектура
description: 'Принадлежность Go Control-Plane, путь выполнения на агенте, границы данных и заметки о работе модуля settings.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/architecture.md
managed_by: sync_private_docs
---
# Настройки платформы, брендинг, номенклатура и интеграции — архитектура

> **Статус:** Активен (Go Control-Plane · `matrices` отложено до v1.1) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** `internal/domains/settings` (7 маршрутов) + `branding` (7 маршрутов) + `nomenclature` (11 маршрутов) + `runtime` (`/api/integrations/*`, `/api/ref-options`, `/api/webhooks*`)
- **Устаревший манифест PHP-плагина (`modules/settings/module.json`):** объявляет провайдер `Novus\Modules\Settings\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполняется исключительно на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковое меню (`route: /settings`, `icon: settings`, `order: 12`, `label: sidebar.settings`)
- **Зависимости:** Отсутствуют

## Заметки по архитектуре времени выполнения

- `panel_settings` поддерживает динамические категории, включая **`sso_external`** (горячая перезагрузка без перезапуска `novus-panel`) и **`enforce_panel_login`**.
- Номенклатура (миграции `0015`–`0018`) отделяет неизменяемые внутренние идентификаторы **UUIDv7** от монотонных человекочитаемых ID (`novus_id.nomenclature_sequences` + `nomenclature_counters`), сериализуемых через `SELECT ... FOR UPDATE`. Уменьшение счётчика ниже достигнутого максимума возвращает `409 counter_value_would_repeat_id`.
- `novus-installer` `v0.2.4-dev+` всегда резервирует `NID-0000000` для начальной учётной записи `global_admin`.
- Совместимость тем: `resources/css/themes.css` задаёт псевдонимы `neon_blue`/`midnight` наряду с `neon-blue`/`nebula`, чтобы Go `branding`, `themeCatalog.js` и миграция `0003` отображались идентично в тёмном и светлом режимах.
- Стандартный лимит Nginx для `/api/branding/upload` составляет `3 MiB`.

## Переменные окружения, влияющие на модуль

- `CLOUDFLARE_API_TOKEN`
- `TELEGRAM_BOT_TOKEN`
- `GEMINI_API_KEY`
- `OPENAI_API_KEY`
- `NOVUS_PANEL_ENV_FILE`

## Структура дерева исходного кода (`modules/settings/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 12 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 16 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 5 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматизированных тестов в репозитории этого модуля |

## Известные ограничения

- В архиве релиза `releases/settings/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` по-прежнему указана версия `1.0.0`.
- Маршруты `/api/matrices*` из устаревшего `api_settings.php` отложены до v1.1 (`0` путей OpenAPI).
