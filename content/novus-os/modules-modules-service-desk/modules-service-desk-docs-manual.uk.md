---
id: module-service-desk-manual
cluster: novus-os
category: modules-modules-service-desk
order: 40
status: stub
version: 1.0.0
title: 'Service Desk (підтримка користувачів і тикети) — посібник користувача та оператора'
description: 'Права доступу, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля service-desk.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/manual.md
managed_by: sync_private_docs
---
# Service Desk (підтримка користувачів і тикети) — посібник користувача та оператора

> **Статус:** Заглушка (без UI та маршрутів) · **ID модуля:** `service-desk` · **Версія:** `1.0.0`

## 1. Огляд

Модуль-заглушка, призначений для тикетів підтримки користувачів. Плагін містить нуль файлів фронтенду, нуль контролерів, нуль маршрутів і лише одну тонку PHP-обгортку (`Services/IncidentService.php`). Активні маршрути панелі `/service-desk` обслуговуються вбудованим Go-доменом **`ims`** у `panel-core`.

## 2. Необхідні права доступу та зіставлення ролей

### Активні права середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- Немає активних маршрутів Go (права `platform.tickets.*` із `module.json` не засіваються в міграції `0014`; використовуйте `ims` / `platform.incident.manage`)

> **Примітка щодо початкового заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.tickets.read`
- `platform.tickets.manage`

Критичні операції зміни даних можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжої перевірки TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес оператора

1. Відкрийте `/service-desk` у `panel-core`, щоб працювати з активними інцидентами **IMS** (модуль `ims`).
2. Для архівування старих закритих рядків `sd_tickets` у `novus_sd` використовуйте воркер `sd_archiver` або викличте `POST /api/ims/service-desk/archive`.

## 4. Змінні середовища та параметри середовища виконання

- `NOVUS_SD_ARCHIVE_MONTHS` *(у домені `ims` процесу `novus-panel`)*

## 5. Активні кінцеві точки Control-Plane (0 шляхів)

Повні схеми запитів і відповідей, а також визначення компонентів наведено в [openapi.yaml](openapi.yaml).

У `panel-core` `0.12.1-dev` немає активних HTTP-маршрутів Go для цього модуля (`docs/openapi.yaml` містить `paths: {}`).

## 6. Усунення несправностей

| Симптом / Помилка | Вирішення |
| --- | --- |
| Чому шлях `/support` порожній або відсутній? | Плагін `service-desk` є заглушкою. Натомість `panel-core` зіставляє `/service-desk` із вбудованим Go-доменом `ims`. |
| Застаріле значення `slots.sidebar.order` у реєстрі | У `registry/index.json` зазначено `order: 1`, тоді як у `module.json` на диску значення оновлено до `order: 17`. |

## 7. Відомі особливості та обмеження

- Модуль-заглушка: 0 файлів фронтенду, 0 контролерів, 0 оголошених маршрутів, 0 виділених шляхів OpenAPI (`paths: {}`).
- Значення `slots.sidebar.order` у `registry/index.json` застаріло (`1` проти `17` на диску).

## 8. Пов’язані посібники

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/knowledge-base/known-limitations.md`
