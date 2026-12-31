---
id: module-bots-public
cluster: novus-os
category: modules-modules-bots
order: 20
status: deferred-v1.1
version: 1.0.0
title: "Платформа Telegram-ботів — публічний огляд"
description: "Планована платформа для керування Telegram-ботами, меню команд ботів, вебхуками, налаштуваннями профілю та рахунками/поверненнями оплати Telegram Stars. Застарілі ресурси PHP і Vue наявні на..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/public.en.md
managed_by: sync_private_docs
---
# Платформа Telegram-ботів

- **ID модуля:** `bots`
- **Статус:** Відкладено до v1.1 (fail-closed у Go)
- **Версія:** `1.0.0` (у реєстрі: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активних шляхів OpenAPI 3.1:** 0 шляхів (0 операцій)

## Короткий огляд

Планована платформа для керування Telegram-ботами, меню команд ботів, вебхуками, налаштуваннями профілю та рахунками/поверненнями оплати Telegram Stars. Застарілі ресурси PHP і Vue наявні на диску, однак Go Control-Plane навмисно не включає всі ендпоїнти `/api/bots/telegram/*` до випуску типізованого контракту агента.

## Можливості

- **Не активне в поточному релізі Go (`0.12.1-dev`).**
- Планована функціональність (за застарілим `api_bots.php`): стан/конфігурація/тест бота, оновлення профілю, керування списком команд, встановлення/видалення вебхука, рахунки Telegram Stars (`invoice-link`, `send-invoice`, `pre-checkout/answer`, `refund-stars`), отримання оновлень через polling і прямі виклики Bot API.
- Для доставлення сповіщень платформи через Telegram (сповіщення/зворотні виклики) використовуйте натомість `Налаштування -> Інтеграції` (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NOVUS_TELEGRAM_CALLBACK_TOKEN`).

## Поточні обмеження та особливості

- Відкладено до v1.1 — нуль активних маршрутів Go та нуль шляхів OpenAPI 3.1 (`paths: {}`).
- Невикористовувана застаріла залежність `grammy` залишається в `panel-core/package.json` на час очищення.
- Застарілі PHP-файли у `src/Backend/` призначені лише для довідки та не виконуються `novus-panel`.

## Дозволи

- `platform.bots.read`
- `platform.bots.manage`
