---
id: module-bots-public
cluster: novus-os
category: modules-modules-bots
order: 20
status: deferred-v1.1
version: 1.0.0
title: "Платформа Telegram-ботов — публичная сводка"
description: "Планируемая платформа для управления Telegram-ботами, меню команд ботов, вебхуками, настройками профиля и счетами/возвратами оплаты Telegram Stars. Устаревшие ресурсы PHP и Vue присутствуют на..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/public.en.md
managed_by: sync_private_docs
---
# Платформа Telegram-ботов

- **ID модуля:** `bots`
- **Статус:** Отложено до v1.1 (fail-closed в Go)
- **Версия:** `1.0.0` (в реестре: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активных путей OpenAPI 3.1:** 0 путей (0 операций)

## Краткий обзор

Планируемая платформа для управления Telegram-ботами, меню команд ботов, вебхуками, настройками профиля и счетами/возвратами оплаты Telegram Stars. Устаревшие ресурсы PHP и Vue присутствуют на диске, однако Go Control-Plane намеренно не включает все эндпоинты `/api/bots/telegram/*` до выпуска типизированного контракта агента.

## Возможности

- **Не активно в текущем релизе Go (`0.12.1-dev`).**
- Планируемая функциональность (по устаревшему `api_bots.php`): состояние/конфигурация/тест бота, обновление профиля, управление списком команд, установка/удаление вебхука, счета Telegram Stars (`invoice-link`, `send-invoice`, `pre-checkout/answer`, `refund-stars`), получение обновлений через polling и прямые вызовы Bot API.
- Для доставки уведомлений платформы через Telegram (оповещения/обратные вызовы) используйте вместо этого `Настройки -> Интеграции` (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NOVUS_TELEGRAM_CALLBACK_TOKEN`).

## Текущие ограничения и особенности

- Отложено до v1.1 — ноль активных маршрутов Go и ноль путей OpenAPI 3.1 (`paths: {}`).
- Неиспользуемая устаревшая зависимость `grammy` остаётся в `panel-core/package.json` на время очистки.
- Устаревшие PHP-файлы в `src/Backend/` предназначены только для справки и не выполняются `novus-panel`.

## Разрешения

- `platform.bots.read`
- `platform.bots.manage`
