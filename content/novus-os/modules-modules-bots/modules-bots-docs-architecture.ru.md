---
id: module-bots-architecture
cluster: novus-os
category: modules-modules-bots
order: 30
status: deferred-v1.1
version: 1.0.0
title: Платформа Telegram-ботов — архитектура
description: Владение Go Control-Plane, путь выполнения на агенте, границы данных и примечания по рантайму для модуля bots.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/architecture.md
managed_by: sync_private_docs
---
# Платформа Telegram-ботов — архитектура

> **Статус:** Отложен до v1.1 (fail-closed в Go) · **Режим рантайма:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница владения

- **Control-Plane (`panel-core`):** Нет — намеренно отсутствует в Go-рантайме `panel-core`
- **Устаревший манифест PHP-плагина (`modules/bots/module.json`):** объявляет провайдер `Novus\Modules\Bots\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочий рантайм выполняется строго в Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковая панель (`route: /bots`, `icon: bot`, `order: 6`, `label: sidebar.bots`)
- **Зависимости:** Нет

## Примечания к проектированию рантайма

- `panel-core/core-go/cmd/audit-go-openapi` явно блокирует `/api/bots/telegram/` как отложенный до v1.1.
- `runtime/delivery/http/handlers_test.go` явно пропускает активацию маршрутов ботов (`"Bots routes are fail-closed until a typed Agent contract exists"`).
- `AppShell.vue` скрывает пункт навигации Боты из активной боковой панели.
- Устаревший файл маршрутов PHP (`src/Backend/Routes/api_bots.php`) определяет 15 запланированных эндпоинтов для конфигурации ботов, команд, вебхуков, платежей Stars, обновлений и прямых вызовов API.

## Переменные окружения, влияющие на этот модуль

- `TELEGRAM_BOT_TOKEN` *(только оповещения платформы)*
- `TELEGRAM_CHAT_ID` *(только оповещения платформы)*
- `NOVUS_TELEGRAM_CALLBACK_TOKEN` *(проверка callback)*

## Структура дерева исходников (`modules/bots/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 4 | Устаревшая эталонная PHP-реализация |
| `src/Frontend/` | 9 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в этом репозитории модулей |

## Известные оговорки

- Отложен до v1.1 — ноль активных Go-маршрутов и ноль путей OpenAPI 3.1 (`paths: {}`).
- Неиспользуемая устаревшая зависимость `grammy` остаётся в `panel-core/package.json` на период очистки.
- Устаревшие PHP-файлы в `src/Backend/` носят справочный характер и не выполняются `novus-panel`.
