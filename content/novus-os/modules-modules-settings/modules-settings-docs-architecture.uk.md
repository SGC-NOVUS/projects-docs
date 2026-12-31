---
id: module-settings-architecture
cluster: novus-os
category: modules-modules-settings
order: 30
status: active
version: 1.1.0
title: Налаштування платформи, брендинг, номенклатура та інтеграції — архітектура
description: 'Належність Go Control-Plane, шлях виконання на агенті, межі даних і нотатки щодо роботи модуля settings.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/architecture.md
managed_by: sync_private_docs
---
# Налаштування платформи, брендинг, номенклатура та інтеграції — архітектура

> **Статус:** Активний (Go Control-Plane · `matrices` відкладено до v1.1) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** `internal/domains/settings` (7 маршрутів) + `branding` (7 маршрутів) + `nomenclature` (11 маршрутів) + `runtime` (`/api/integrations/*`, `/api/ref-options`, `/api/webhooks*`)
- **Застарілий маніфест PHP-плагіна (`modules/settings/module.json`):** оголошує провайдер `Novus\Modules\Settings\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконується виключно на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічне меню (`route: /settings`, `icon: settings`, `order: 12`, `label: sidebar.settings`)
- **Залежності:** Відсутні

## Нотатки щодо архітектури часу виконання

- `panel_settings` підтримує динамічні категорії, включно зі **`sso_external`** (гаряче перезавантаження без перезапуску `novus-panel`) і **`enforce_panel_login`**.
- Номенклатура (міграції `0015`–`0018`) відокремлює незмінні внутрішні ідентифікатори **UUIDv7** від монотонних людиночитних ID (`novus_id.nomenclature_sequences` + `nomenclature_counters`), що серіалізуються через `SELECT ... FOR UPDATE`. Зменшення лічильника нижче досягнутого максимуму повертає `409 counter_value_would_repeat_id`.
- `novus-installer` `v0.2.4-dev+` завжди резервує `NID-0000000` для початкового облікового запису `global_admin`.
- Сумісність тем: `resources/css/themes.css` задає псевдоніми `neon_blue`/`midnight` поряд із `neon-blue`/`nebula`, щоб Go `branding`, `themeCatalog.js` і міграція `0003` відображалися ідентично в темному та світлому режимах.
- Типовий ліміт Nginx для `/api/branding/upload` становить `3 MiB`.

## Змінні середовища, що впливають на модуль

- `CLOUDFLARE_API_TOKEN`
- `TELEGRAM_BOT_TOKEN`
- `GEMINI_API_KEY`
- `OPENAI_API_KEY`
- `NOVUS_PANEL_ENV_FILE`

## Структура дерева вихідного коду (`modules/settings/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 12 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 16 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 5 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматизованих тестів у репозиторії цього модуля |

## Відомі обмеження

- В архіві релізу `releases/settings/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі зазначено версію `1.0.0`.
- Маршрути `/api/matrices*` із застарілого `api_settings.php` відкладено до v1.1 (`0` шляхів OpenAPI).
