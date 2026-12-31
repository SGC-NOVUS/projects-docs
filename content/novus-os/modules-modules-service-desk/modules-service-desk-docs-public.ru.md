---
id: module-service-desk-public
cluster: novus-os
category: modules-modules-service-desk
order: 20
status: stub
version: 1.0.0
title: "Service Desk (поддержка пользователей и тикеты) — публичная сводка"
description: "Пакет-заглушка модуля, предназначенный для тикетов поддержки пользователей. Плагин не содержит файлов фронтенда, контроллеров и маршрутов, а лишь одну тонкую PHP-обертку (`S..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/public.en.md
managed_by: sync_private_docs
---
# Service Desk (поддержка пользователей и тикеты)

- **ID модуля:** `service-desk`
- **Статус:** заглушка (нет UI, нет маршрутов)
- **Версия:** `1.0.0` (в реестре: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 0 путей (0 операций)

## Краткое описание

Пакет-заглушка модуля, предназначенный для тикетов поддержки пользователей. Плагин не содержит файлов фронтенда, контроллеров и маршрутов, а лишь одну тонкую PHP-обертку (`Services/IncidentService.php`). Активные маршруты панели `/service-desk` обслуживаются встроенным Go-доменом **`ims`** в `panel-core`.

## Возможности

- **Модуль-заглушка — в `0.12.1-dev` отсутствуют отдельный интерфейс тикетов и маршруты API.**
- Для отслеживания инцидентов и архивации тикетов используйте встроенный раздел панели **Overview -> IMS / Service Desk** (`/service-desk`, на базе Go-домена `ims`).

## Текущие ограничения и оговорки

- Модуль-заглушка: 0 файлов фронтенда, 0 контроллеров, 0 объявленных маршрутов, 0 выделенных путей OpenAPI (`paths: {}`).
- Значение `slots.sidebar.order` в `registry/index.json` устарело (`1` вместо `17` на диске).

## Разрешения

- `platform.tickets.read`
- `platform.tickets.manage`
