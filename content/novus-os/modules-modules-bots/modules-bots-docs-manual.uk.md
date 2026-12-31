---
id: module-bots-manual
cluster: novus-os
category: modules-modules-bots
order: 40
status: deferred-v1.1
version: 1.0.0
title: "Платформа Telegram-ботів — посібник користувача й оператора"
description: "Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля bots."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/manual.md
managed_by: sync_private_docs
---
# Платформа Telegram-ботів — посібник користувача й оператора

> **Статус:** Відкладено до v1.1 (fail-closed у Go) · **ID модуля:** `bots` · **Версія:** `1.0.0`

## 1. Огляд

Запланована платформа для керування Telegram-ботами, меню команд ботів, вебхуками, налаштуваннями профілів та рахунками/поверненнями Telegram Stars. Застарілі ресурси PHP і Vue наявні на диску, але Go Control-Plane навмисно виключає всі кінцеві точки `/api/bots/telegram/*` до виходу типізованого контракту агента.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.bots.read` (додано в `0014`, виконання відкладено до v1.1)
- `platform.bots.manage` (додано в `0014`, виконання відкладено до v1.1)

> **Примітка щодо ініціалізації ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.bots.read`
- `platform.bots.manage`

Чутливі операції змін можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжої перевірки TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес

1. Не очікуйте відповіді від `/services/bots` або `/api/bots/telegram/*` у `panel-core` `0.12.1-dev` — усі запити навмисно відхиляються за принципом fail-closed.
2. Щоб увімкнути вихідні сповіщення Telegram уже сьогодні, налаштуйте `TELEGRAM_BOT_TOKEN` і `TELEGRAM_CHAT_ID` у `panel-core`: **Administration -> Settings -> Integrations**.
3. Щоб відстежувати готовність v1.1, перевіряйте `panel-core/core-go/cmd/audit-go-openapi/main.go` та `panel-core/docs/knowledge-base/known-limitations.md`.

## 4. Змінні середовища та параметри виконання

- `TELEGRAM_BOT_TOKEN` *(лише сповіщення платформи)*
- `TELEGRAM_CHAT_ID` *(лише сповіщення платформи)*
- `NOVUS_TELEGRAM_CALLBACK_TOKEN` *(перевірка зворотних викликів)*

## 5. Активні кінцеві точки Control-Plane (0 шляхів)

Повні схеми запитів/відповідей та визначення компонентів див. у [openapi.yaml](openapi.yaml).

У `panel-core` `0.12.1-dev` немає активних HTTP-маршрутів Go для цього модуля (`docs/openapi.yaml` містить `paths: {}`).

## 6. Усунення несправностей

| Симптом / Помилка | Рішення |
| --- | --- |
| 404 / відсутні маршрути `/api/bots/telegram/*` | Очікувана поведінка в `0.12.1-dev`. Керування ботами відкладено до v1.1, доки не буде реалізовано типізований контракт агента. |
| Пункт меню Bots відсутній на бічній панелі | Очікувана поведінка — `AppShell.vue` виключає відкладені модулі v1.1 із `NAV_GROUPS`. |

## 7. Відомі обмеження та застереження

- Відкладено до v1.1 — нуль активних маршрутів Go та нуль шляхів OpenAPI 3.1 (`paths: {}`).
- Невикористовувана застаріла залежність `grammy` залишається в `panel-core/package.json` на час очищення.
- Застарілі файли PHP у `src/Backend/` призначені лише для довідки й не виконуються `novus-panel`.

## 8. Пов'язані посібники

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/api-reference/rest_endpoints.md`
