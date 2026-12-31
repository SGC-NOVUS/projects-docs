---
id: module-users-architecture
cluster: novus-os
category: modules-modules-users
order: 30
status: active
version: 1.0.0
title: "Каталог користувачів і життєвий цикл облікових записів — Архітектура"
description: "Належність до Go control-plane, шлях виконання через агента, межі даних та примітки щодо середовища виконання для модуля users."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/architecture.md
managed_by: sync_private_docs
---
# Каталог користувачів і життєвий цикл облікових записів — Архітектура

> **Статус:** Активний (Go control-plane) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа володіння

- **Control-plane (`panel-core`):** `internal/domains/users` (20 маршрутів mux)
- **Застарілий маніфест PHP-плагіна (`modules/users/module.json`):** вказує провайдер `Novus\Modules\Users\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконується суворо на Go (`novus-panel` / `novus-id`).
- **Слот інтерфейсу:** Бічна панель (`route: /users`, `icon: users`, `order: 10`, `label: sidebar.users`)
- **Залежності:** Відсутні

## Особливості архітектури середовища виконання

- Внутрішні первинні ключі використовують **UUIDv7** (`nid_id`), тоді як зовнішні ідентифікатори користувачів використовують монотонну номенклатуру **`NID-`** (`NID-0000000` зарезервовано для першого `global_admin`).
- Авторитетні таблиці містяться в PostgreSQL 18 `novus_id` (міграції `0001`, `0003`, `0014`).
- Враховуйте **7 попередньо створених ролей**: `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin` (системних ролей `reseller`, `manager`, `support` або `client` не існує).
- Облікові записи з роллю `system_admin` суворо вимагають попередньо зареєстрованого WebAuthn Passkey (інакше повертається `identity_mfa_unavailable`).

## Змінні середовища, що впливають на модуль

- Специфічні для модуля обов’язкові змінні середовища відсутні.

## Структура дерева вихідного коду (`modules/users/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 4 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 7 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хостового агента розташована в `SGC-NOVUS/agent-core` |
| `database/` | 1 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматичних тестів у репозиторії цього модуля |

## Відомі обмеження

- Застарілі PHP-файли в `src/Backend/` замінено реалізацією `core-go/internal/domains/users`.
