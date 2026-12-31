---
id: module-databases-public
cluster: novus-os
category: modules-modules-databases
order: 20
status: active
version: 1.0.0
title: Бази даних (керування PostgreSQL і MariaDB) — Публічне зведення
description: 'Керує клієнтськими та робочими базами даних (MariaDB 11.4+ і PostgreSQL
  18) на зареєстрованих вузлах агентів: CRUD баз даних і користувачів, надання прав,
  перегляд таблиць, скидання привілеїв, експорт SQL...'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/public.en.md
managed_by: sync_private_docs
---
# Бази даних (керування PostgreSQL і MariaDB)

- **ID модуля:** `databases`
- **Статус:** Активний (Go control-plane)
- **Версія:** `1.0.0` (у реєстрі: `1.0.0`)
- **Режим середовища виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 23 шляхи (23 операції)

## Зведення

Керує клієнтськими та робочими базами даних (MariaDB 11.4+ і PostgreSQL 18) на зареєстрованих вузлах агентів: CRUD баз даних і користувачів, надання прав, перегляд таблиць, скидання привілеїв, експорт SQL, попередній перегляд/виконання міграцій та захищене за допомогою mTLS перенесення артефактів `restore/copy`.

## Можливості

- Виявлення вузлів із підтримкою баз даних (`/api/databases/nodes`), перегляд списку баз даних (`/api/databases/list`), прив'язок (`/mapping`), таблиць (`/tables`), користувачів (`/users`) і прав (`/grants`).
- Створення та видалення баз даних (`/create`, `/drop`), керування користувачами (`/users/create`, `/users/password`, `/users/drop`), надання й відкликання привілеїв (`/grant`, `/revoke`) та скидання кешу привілеїв (`/flush-privileges`).
- Експорт SQL-дампів (`/api/databases/export`), попередній перегляд і виконання міграцій схем (`/migration/preview`, `/migration/run`), а також міжвузлове копіювання та відновлення `restore/copy` з опитуванням статусу (`/restore/copy`, `/restore/copy/status`).
- Керування базами даних на рівні екземплярів (`/api/instances/databases*`: список, створення, видалення, скидання пароля).

## Поточні обмеження та примітки

- Бази даних Control-Plane (`novus_os`, `novus_id`, `novus_sd`) навмисно заблоковано в інтерфейсі та API керування клієнтськими базами даних.
- Застарілі PHP-файли в `src/Backend/` замінено на `core-go/internal/domains/databases`.

## Дозволи

- `platform.databases.read`
- `platform.databases.manage`
