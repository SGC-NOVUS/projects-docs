---
id: module-service-desk-public
cluster: novus-os
category: modules-modules-service-desk
order: 20
status: stub
version: 1.0.0
title: "Service Desk (підтримка користувачів і тікети) — публічне зведення"
description: "Пакет-заглушка модуля, призначений для тікетів підтримки користувачів. Плагін не містить файлів фронтенду, контролерів і маршрутів, а лише одну тонку PHP-обгортку (`S..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/public.en.md
managed_by: sync_private_docs
---
# Service Desk (підтримка користувачів і тікети)

- **ID модуля:** `service-desk`
- **Статус:** заглушка (немає UI, немає маршрутів)
- **Версія:** `1.0.0` (у реєстрі: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 0 шляхів (0 операцій)

## Стислий опис

Пакет-заглушка модуля, призначений для тікетів підтримки користувачів. Плагін не містить файлів фронтенду, контролерів і маршрутів, а лише одну тонку PHP-обгортку (`Services/IncidentService.php`). Активні маршрути панелі `/service-desk` обслуговуються вбудованим Go-доменом **`ims`** у `panel-core`.

## Можливості

- **Модуль-заглушка — у `0.12.1-dev` відсутні окремий інтерфейс тікетів та маршрути API.**
- Для відстеження інцидентів та архівації тікетів використовуйте вбудований розділ панелі **Overview -> IMS / Service Desk** (`/service-desk`, на базі Go-домену `ims`).

## Поточні обмеження та застереження

- Модуль-заглушка: 0 файлів фронтенду, 0 контролерів, 0 оголошених маршрутів, 0 виділених шляхів OpenAPI (`paths: {}`).
- Значення `slots.sidebar.order` у `registry/index.json` застаріло (`1` замість `17` на диску).

## Дозволи

- `platform.tickets.read`
- `platform.tickets.manage`
