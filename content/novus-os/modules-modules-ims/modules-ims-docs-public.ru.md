---
id: module-ims-public
cluster: novus-os
category: modules-modules-ims
order: 20
status: active
version: 1.0.0
title: IMS (система управления инцидентами) — Публичная сводка
description: 'Отслеживает инфраструктурные инциденты, сбои, окна обслуживания, предпросмотр
  уровня критичности/SLA, переходы жизненного цикла инцидентов, тестовые уведомления
  Telegram и архивирование закрытых записей `sd_ticke...'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/public.en.md
managed_by: sync_private_docs
---
# IMS (система управления инцидентами)

- **ID модуля:** `ims`
- **Статус:** Активен (Go control-plane)
- **Версия:** `1.0.0` (в реестре: `1.0.0`)
- **Режим среды выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 11 путей (11 операций)

## Сводка

Отслеживает инфраструктурные инциденты, сбои, окна обслуживания, предпросмотр уровня критичности/SLA, переходы жизненного цикла инцидентов, тестовые уведомления Telegram и архивирование закрытых записей `sd_tickets` в изолированной базе данных `novus_sd` на PostgreSQL 18.

## Возможности

- Просмотр списка, получение, проверка, создание, обновление, закрытие и удаление инфраструктурных инцидентов (`/api/ims/incidents*`).
- Просмотр сводной статистики инцидентов (`/api/ims/stats`) и предпросмотр целевых показателей SLA (`/api/ims/sla/preview`).
- Тестирование уведомлений об инцидентах в Telegram (`/api/ims/telegram/test`).
- Архивирование устаревших закрытых тикетов Service Desk (`/api/ims/service-desk/archive`).

## Текущие ограничения и примечания

- Значение `slots.sidebar.order` в `registry/index.json` устарело (`2` в реестре против `1` на диске).
- Устаревшие PHP-файлы в `src/Backend/` заменены на `core-go/internal/domains/ims`.

## Разрешения

- `platform.ims.read`
- `platform.ims.manage`
