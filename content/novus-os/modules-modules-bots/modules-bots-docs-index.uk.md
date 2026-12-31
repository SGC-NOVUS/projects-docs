---
id: module-bots-index
cluster: novus-os
category: modules-modules-bots
order: 10
status: deferred-v1.1
version: 1.0.0
title: "Платформа ботів Telegram"
description: "Запланована платформа для керування ботами Telegram, меню команд ботів, вебхуками, налаштуваннями профілю та рахунками/поверненнями Telegram Stars. Застарілі ресурси PHP і Vue існують на..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/index.md
managed_by: sync_private_docs
---
# Платформа ботів Telegram

> **Статус:** Відкладено до v1.1 (fail-closed у Go) · **ID модуля:** `bots` · **Версія на диску:** `1.0.0` · **Версія в реєстрі:** `1.0.0`

Запланована платформа для керування ботами Telegram, меню команд ботів, вебхуками, налаштуваннями профілю та рахунками/поверненнями Telegram Stars. Застарілі ресурси PHP і Vue присутні на диску, однак Go Control-Plane навмисно виключає всі кінцеві точки `/api/bots/telegram/*` до випуску типізованого контракту агента.

## Ключові можливості

- **Не активний у поточному Go-релізі (`0.12.1-dev`).**
- Запланована поверхня (за застарілим `api_bots.php`): стан/конфігурація/тест бота, оновлення профілю, керування списком команд, встановлення/видалення вебхука, рахунки Telegram Stars (`invoice-link`, `send-invoice`, `pre-checkout/answer`, `refund-stars`), опитування оновлень і прямі виклики Bot API.
- Для доставлення платформних сповіщень через Telegram (сповіщення/колбеки) використовуйте натомість `Settings -> Integrations` (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NOVUS_TELEGRAM_CALLBACK_TOKEN`).

## Розділи документації

| Документ | Аудиторія | Вміст |
| --- | --- | --- |
| [Публічне резюме](public.en.md) | Усі користувачі | Стислий публічний огляд, синхронізований із порталом документації |
| [Архітектура](architecture.md) | Інженери / SRE | Належність до Go Control-Plane, транспорт агента, сховище БД та експлуатаційні межі |
| [Посібник користувача й оператора](manual.md) | Користувачі / Оператори / Адміністратори | Дозволи, покроковий робочий процес, змінні середовища й усунення несправностей |
| [Технічна специфікація](technical-spec.md) | Розробники / Інтегратори | Перевірені метадані маніфесту, перелік вихідних файлів, усі 0 активних маршрутів і статус пакування |
| [Зріз OpenAPI 3.1](openapi.yaml) | Інтегратори | Машиночитний контракт (0 шляхів, 0 операцій, витягнутих із `panel-core`) |

## Пов'язана документація платформи

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/api-reference/rest_endpoints.md`
