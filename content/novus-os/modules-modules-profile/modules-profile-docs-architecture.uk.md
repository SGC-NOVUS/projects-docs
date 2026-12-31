---
id: module-profile-architecture
cluster: novus-os
category: modules-modules-profile
order: 30
status: active
version: 1.0.0
title: 'Профіль оператора, Passkey, API-ключі та SSH-ключі — архітектура'
description: 'Зона відповідальності Go Control-Plane, шлях виконання агента, межі даних і примітки щодо середовища виконання для модуля profile.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/architecture.md
managed_by: sync_private_docs
---
# Профіль оператора, Passkey, API-ключі та SSH-ключі — архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим середовища виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** `internal/domains/profile` (6 Go-файлів, 18 маршрутів mux) + `internal/domains/security` (допоміжний обробник облікового запису API-ключа `GET /api/client/account`)
- **Застарілий маніфест PHP-плагіна (`modules/profile/module.json`):** оголошує провайдер `Novus\Modules\Profile\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконання функціонує суто на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Меню користувача (`route: /profile`, `icon: user`, `label: user_menu.profile`)
- **Залежності:** `users` (>=1.0.0)

## Примітки щодо архітектури середовища виконання

- Обслуговує 14 маршрутів `/api/profile*` і 3 маршрути `/api/client/account/ssh-keys*` у `internal/domains/profile`.
- Зведення облікового запису за API-ключем (`GET /api/client/account`) розміщене поруч із `/api/auth/api-keys*` у `internal/domains/security/delivery/http/api_keys.go`.
- Завантажені аватари безпечно зберігаються поза кореневими каталогами вебсервера й віддаються через `/api/profile/avatar/`.
- Відв’язування соціального облікового запису відхиляється, якщо це останній наявний спосіб входу користувача, щоб запобігти самоблокуванню.

## Змінні середовища, що впливають на модуль

- Обов’язкові змінні середовища, специфічні для цього модуля, відсутні.

## Структура вихідного коду (`modules/profile/`)

| Рівень | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 6 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 8 | Вихідний код Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка агента хоста розміщена в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматизованих тестів у цьому репозиторії модуля |

## Відомі особливості та обмеження

- Маршрут `/api/client/account` зіставлено зі зрізом OpenAPI модуля `security` (власник — `security/delivery/http/api_keys.go`), тоді як шляхи SSH-ключів `/api/client/account/ssh-keys*` належать модулю `profile`.
