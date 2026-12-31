---
id: module-ims-public
cluster: novus-os
category: modules-modules-ims
order: 20
status: active
version: 1.0.0
title: IMS (система керування інцидентами) — Публічне зведення
description: 'Відстежує інфраструктурні інциденти, збої, вікна обслуговування, попередній
  перегляд рівня критичності/SLA, переходи життєвого циклу інцидентів, тестові сповіщення
  Telegram та архівування закритих записів `sd_ticke...'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/public.en.md
managed_by: sync_private_docs
---
# IMS (система керування інцидентами)

- **ID модуля:** `ims`
- **Статус:** Активний (Go control-plane)
- **Версія:** `1.0.0` (у реєстрі: `1.0.0`)
- **Режим середовища виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 11 шляхів (11 операцій)

## Зведення

Відстежує інфраструктурні інциденти, збої, вікна обслуговування, попередній перегляд рівня критичності/SLA, переходи життєвого циклу інцидентів, тестові сповіщення Telegram та архівування закритих записів `sd_tickets` в ізольованій базі даних `novus_sd` на PostgreSQL 18.

## Можливості

- Перегляд списку, отримання, перевірка, створення, оновлення, закриття та видалення інфраструктурних інцидентів (`/api/ims/incidents*`).
- Перегляд зведеної статистики інцидентів (`/api/ims/stats`) і попередній перегляд цільових показників SLA (`/api/ims/sla/preview`).
- Тестування сповіщень про інциденти в Telegram (`/api/ims/telegram/test`).
- Архівування застарілих закритих тікетів Service Desk (`/api/ims/service-desk/archive`).

## Поточні обмеження та примітки

- Значення `slots.sidebar.order` у `registry/index.json` застаріло (`2` у реєстрі проти `1` на диску).
- Застарілі PHP-файли в `src/Backend/` замінено на `core-go/internal/domains/ims`.

## Дозволи

- `platform.ims.read`
- `platform.ims.manage`
