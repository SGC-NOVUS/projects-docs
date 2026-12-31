---
id: module-bots-architecture
cluster: novus-os
category: modules-modules-bots
order: 30
status: deferred-v1.1
version: 1.0.0
title: Платформа Telegram-ботів — архітектура
description: Володіння Go Control-Plane, шлях виконання на агенті, межі даних і примітки щодо рантайму для модуля bots.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/architecture.md
managed_by: sync_private_docs
---
# Платформа Telegram-ботів — архітектура

> **Статус:** Відкладено до v1.1 (fail-closed у Go) · **Режим рантайму:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа володіння

- **Control-Plane (`panel-core`):** Немає — навмисно відсутній у Go-рантаймі `panel-core`
- **Застарілий маніфест PHP-плагіна (`modules/bots/module.json`):** оголошує провайдер `Novus\Modules\Bots\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робочий рантайм виконується строго в Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічна панель (`route: /bots`, `icon: bot`, `order: 6`, `label: sidebar.bots`)
- **Залежності:** Немає

## Примітки до проєктування рантайму

- `panel-core/core-go/cmd/audit-go-openapi` явно блокує `/api/bots/telegram/` як відкладений до v1.1.
- `runtime/delivery/http/handlers_test.go` явно пропускає активацію маршрутів ботів (`"Bots routes are fail-closed until a typed Agent contract exists"`).
- `AppShell.vue` приховує пункт навігації Боти з активної бічної панелі.
- Застарілий файл маршрутів PHP (`src/Backend/Routes/api_bots.php`) визначає 15 запланованих ендпоінтів для конфігурації ботів, команд, вебхуків, платежів Stars, оновлень і прямих викликів API.

## Змінні середовища, що впливають на цей модуль

- `TELEGRAM_BOT_TOKEN` *(лише сповіщення платформи)*
- `TELEGRAM_CHAT_ID` *(лише сповіщення платформи)*
- `NOVUS_TELEGRAM_CALLBACK_TOKEN` *(перевірка callback)*

## Структура дерева вихідного коду (`modules/bots/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 4 | Застаріла еталонна PHP-реалізація |
| `src/Frontend/` | 9 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматизованих тестів у цьому репозиторії модулів |

## Відомі застереження

- Відкладено до v1.1 — нуль активних Go-маршрутів і нуль шляхів OpenAPI 3.1 (`paths: {}`).
- Невикористовувана застаріла залежність `grammy` залишається в `panel-core/package.json` на період очищення.
- Застарілі PHP-файли в `src/Backend/` мають довідковий характер і не виконуються `novus-panel`.
