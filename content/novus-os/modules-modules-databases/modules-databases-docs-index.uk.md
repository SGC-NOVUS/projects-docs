---
id: module-databases-index
cluster: novus-os
category: modules-modules-databases
order: 10
status: active
version: 1.0.0
title: Бази даних (керування PostgreSQL і MariaDB)
description: 'Керує клієнтськими базами даних і базами робочих навантажень (MariaDB 11.4+ і PostgreSQL 18) на зареєстрованих вузлах агентів: CRUD баз/користувачів, права, перегляд таблиць, скидання привілеїв, SQ...'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/databases/docs/index.md
managed_by: sync_private_docs
---
# Бази даних (керування PostgreSQL і MariaDB)

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `databases` · **Версія на диску:** `1.0.0` · **Версія в реєстрі:** `1.0.0`

Керує клієнтськими базами даних і базами робочих навантажень (MariaDB 11.4+ і PostgreSQL 18) на зареєстрованих вузлах агентів: CRUD баз даних і користувачів, права доступу, перегляд таблиць, скидання привілеїв, експорт SQL, попередній перегляд і запуск міграцій, а також захищене за допомогою mTLS передавання артефактів `restore/copy`.

## Ключові можливості

- Виявлення вузлів із підтримкою баз даних (`/api/databases/nodes`), отримання списку баз даних (`/api/databases/list`), перегляд зіставлень (`/mapping`), таблиць (`/tables`), користувачів (`/users`) і прав (`/grants`).
- Створення й видалення баз даних (`/create`, `/drop`), керування користувачами (`/users/create`, `/users/password`, `/users/drop`), надання й відкликання привілеїв (`/grant`, `/revoke`), а також скидання привілеїв (`/flush-privileges`).
- Експорт дампів SQL (`/api/databases/export`), попередній перегляд і виконання міграцій схем (`/migration/preview`, `/migration/run`), а також міжвузлове копіювання й відновлення `restore/copy` з опитуванням статусу (`/restore/copy`, `/restore/copy/status`).
- Керування базами даних у межах інстансу (`/api/instances/databases*`: список, створення, видалення, скидання пароля).

## Розділи документації

| Документ | Аудиторія | Зміст |
| --- | --- | --- |
| [Публічне зведення](public.en.md) | Усі користувачі | Короткий публічний огляд, синхронізований із порталом документації |
| [Архітектура](architecture.md) | Інженери / SRE | Зона відповідальності Go Control-Plane, транспорт агента, зберігання БД та експлуатаційні межі |
| [Посібник користувача й оператора](manual.md) | Користувачі / оператори / адміністратори | Права доступу, покроковий робочий процес, змінні середовища та усунення несправностей |
| [Технічна специфікація](technical-spec.md) | Розробники / інтегратори | Перевірені метадані маніфесту, перелік вихідних файлів, усі 23 активні маршрути та статус пакування |
| [Зріз OpenAPI 3.1](openapi.yaml) | Інтегратори | Машиночитний контракт (23 шляхи, 23 операції, витягнуті з `panel-core`) |

## Пов’язана документація платформи

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/manual/resources/databases.md`
- `panel-core/docs/reference/database-migrations.md`
