---
id: module-bots-manual
cluster: novus-os
category: modules-modules-bots
order: 40
status: deferred-v1.1
version: 1.0.0
title: "Платформа Telegram-ботов — руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля bots."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/manual.md
managed_by: sync_private_docs
---
# Платформа Telegram-ботов — руководство пользователя и оператора

> **Статус:** Отложен до v1.1 (fail-closed в Go) · **ID модуля:** `bots` · **Версия:** `1.0.0`

## 1. Обзор

Планируемая платформа для управления Telegram-ботами, меню команд ботов, вебхуками, настройками профилей и счетами/возвратами Telegram Stars. Устаревшие ресурсы PHP и Vue присутствуют на диске, однако Go Control-Plane намеренно исключает все эндпоинты `/api/bots/telegram/*` до выпуска типизированного контракта агента.

## 2. Необходимые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.bots.read` (добавлено в `0014`, выполнение отложено до v1.1)
- `platform.bots.manage` (добавлено в `0014`, выполнение отложено до v1.1)

> **Примечание об инициализации ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных привилегий**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.bots.read`
- `platform.bots.manage`

Критичные операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая свежую проверку TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. Не ожидайте ответа от `/services/bots` или `/api/bots/telegram/*` в `panel-core` `0.12.1-dev` — все запросы намеренно отклоняются по принципу fail-closed.
2. Чтобы включить исходящие оповещения Telegram уже сегодня, настройте `TELEGRAM_BOT_TOKEN` и `TELEGRAM_CHAT_ID` в `panel-core`: **Administration -> Settings -> Integrations**.
3. Чтобы отслеживать готовность v1.1, проверяйте `panel-core/core-go/cmd/audit-go-openapi/main.go` и `panel-core/docs/knowledge-base/known-limitations.md`.

## 4. Переменные окружения и параметры среды выполнения

- `TELEGRAM_BOT_TOKEN` *(только оповещения платформы)*
- `TELEGRAM_CHAT_ID` *(только оповещения платформы)*
- `NOVUS_TELEGRAM_CALLBACK_TOKEN` *(проверка обратных вызовов)*

## 5. Активные эндпоинты Control-Plane (0 путей)

Полные схемы запросов/ответов и определения компонентов см. в [openapi.yaml](openapi.yaml).

В `panel-core` `0.12.1-dev` нет активных HTTP-маршрутов Go для этого модуля (`docs/openapi.yaml` содержит `paths: {}`).

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| 404 / отсутствуют маршруты `/api/bots/telegram/*` | Ожидаемое поведение в `0.12.1-dev`. Управление ботами отложено до v1.1, пока не будет реализован типизированный контракт агента. |
| Пункт меню Bots отсутствует на боковой панели | Ожидаемое поведение — `AppShell.vue` исключает отложенные модули v1.1 из `NAV_GROUPS`. |

## 7. Известные ограничения и особенности

- Отложен до v1.1 — ноль активных маршрутов Go и ноль путей OpenAPI 3.1 (`paths: {}`).
- Неиспользуемая устаревшая зависимость `grammy` остаётся в `panel-core/package.json` на время очистки.
- Устаревшие файлы PHP в `src/Backend/` предназначены только для справки и не выполняются `novus-panel`.

## 8. Связанные руководства

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/api-reference/rest_endpoints.md`
