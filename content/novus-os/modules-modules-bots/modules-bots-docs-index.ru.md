---
id: module-bots-index
cluster: novus-os
category: modules-modules-bots
order: 10
status: deferred-v1.1
version: 1.0.0
title: "Платформа ботов Telegram"
description: "Запланированная платформа для управления ботами Telegram, меню команд ботов, вебхуками, настройками профиля и счетами/возвратами Telegram Stars. Устаревшие ресурсы PHP и Vue существуют на..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/index.md
managed_by: sync_private_docs
---
# Платформа ботов Telegram

> **Статус:** Отложено до v1.1 (fail-closed в Go) · **ID модуля:** `bots` · **Версия на диске:** `1.0.0` · **Версия в реестре:** `1.0.0`

Запланированная платформа для управления ботами Telegram, меню команд ботов, вебхуками, настройками профиля и счетами/возвратами Telegram Stars. Устаревшие ресурсы PHP и Vue присутствуют на диске, однако Go Control-Plane намеренно исключает все конечные точки `/api/bots/telegram/*` до выпуска типизированного контракта агента.

## Ключевые возможности

- **Не активен в текущем Go-релизе (`0.12.1-dev`).**
- Запланированная поверхность (по устаревшему `api_bots.php`): состояние/конфигурация/тест бота, обновление профиля, управление списком команд, установка/удаление вебхука, счета Telegram Stars (`invoice-link`, `send-invoice`, `pre-checkout/answer`, `refund-stars`), опрос обновлений и прямые вызовы Bot API.
- Для доставки платформенных уведомлений через Telegram (оповещения/колбэки) используйте вместо этого `Settings -> Integrations` (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NOVUS_TELEGRAM_CALLBACK_TOKEN`).

## Разделы документации

| Документ | Аудитория | Содержание |
| --- | --- | --- |
| [Публичное резюме](public.en.md) | Все пользователи | Краткий публичный обзор, синхронизируемый с порталом документации |
| [Архитектура](architecture.md) | Инженеры / SRE | Принадлежность к Go Control-Plane, транспорт агента, хранилище БД и эксплуатационные границы |
| [Руководство пользователя и оператора](manual.md) | Пользователи / Операторы / Администраторы | Разрешения, пошаговый рабочий процесс, переменные окружения и устранение неполадок |
| [Техническая спецификация](technical-spec.md) | Разработчики / Интеграторы | Проверенные метаданные манифеста, перечень исходных файлов, все 0 активных маршрутов и статус упаковки |
| [Срез OpenAPI 3.1](openapi.yaml) | Интеграторы | Машиночитаемый контракт (0 путей, 0 операций, извлечённых из `panel-core`) |

## Связанная документация платформы

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/api-reference/rest_endpoints.md`
