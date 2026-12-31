---
id: module-service-desk-manual
cluster: novus-os
category: modules-modules-service-desk
order: 40
status: stub
version: 1.0.0
title: 'Service Desk (поддержка пользователей и тикеты) — руководство пользователя и оператора'
description: 'Права доступа, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля service-desk.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/manual.md
managed_by: sync_private_docs
---
# Service Desk (поддержка пользователей и тикеты) — руководство пользователя и оператора

> **Статус:** Заглушка (без UI и маршрутов) · **ID модуля:** `service-desk` · **Версия:** `1.0.0`

## 1. Обзор

Модуль-заглушка, предназначенный для обработки тикетов поддержки пользователей. Плагин не содержит файлов фронтенда, контроллеров и маршрутов — в нём есть лишь одна тонкая PHP-обёртка (`Services/IncidentService.php`). Активные маршруты панели `/service-desk` обслуживаются встроенным Go-доменом **`ims`** в `panel-core`.

## 2. Необходимые права доступа и сопоставление ролей

### Активные права среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- Нет активных маршрутов Go (права `platform.tickets.*` из `module.json` не засеваются в миграции `0014`; используйте `ims` / `platform.incident.manage`)

> **Примечание о заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.tickets.read`
- `platform.tickets.manage`

Критические изменяющие операции могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повтором запроса.

## 3. Пошаговый рабочий процесс оператора

1. Откройте `/service-desk` в `panel-core`, чтобы работать с активными инцидентами **IMS** (модуль `ims`).
2. Для архивирования старых закрытых строк `sd_tickets` в `novus_sd` используйте воркер `sd_archiver` или вызовите `POST /api/ims/service-desk/archive`.

## 4. Переменные окружения и параметры среды выполнения

- `NOVUS_SD_ARCHIVE_MONTHS` *(в домене `ims` процесса `novus-panel`)*

## 5. Активные конечные точки Control-Plane (0 путей)

Полные схемы запросов и ответов, а также определения компонентов приведены в [openapi.yaml](openapi.yaml).

В `panel-core` `0.12.1-dev` нет активных HTTP-маршрутов Go для этого модуля (`docs/openapi.yaml` содержит `paths: {}`).

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| Почему путь `/support` пуст или отсутствует? | Плагин `service-desk` является заглушкой. Вместо него `panel-core` направляет `/service-desk` на встроенный Go-домен `ims`. |
| Устаревшее значение `slots.sidebar.order` в реестре | В `registry/index.json` указано `order: 1`, тогда как в `module.json` на диске значение обновлено до `order: 17`. |

## 7. Известные особенности и ограничения

- Модуль-заглушка: 0 файлов фронтенда, 0 контроллеров, 0 объявленных маршрутов, 0 выделенных путей OpenAPI (`paths: {}`).
- Значение `slots.sidebar.order` в `registry/index.json` устарело (`1` вместо `17` на диске).

## 8. Связанные руководства

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/knowledge-base/known-limitations.md`
