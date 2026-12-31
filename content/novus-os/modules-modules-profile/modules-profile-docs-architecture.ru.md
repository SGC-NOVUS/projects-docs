---
id: module-profile-architecture
cluster: novus-os
category: modules-modules-profile
order: 30
status: active
version: 1.0.0
title: 'Профиль оператора, Passkey, API-ключи и SSH-ключи — архитектура'
description: 'Зона ответственности Go Control-Plane, путь выполнения агента, границы данных и замечания о среде выполнения для модуля profile.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/architecture.md
managed_by: sync_private_docs
---
# Профиль оператора, Passkey, API-ключи и SSH-ключи — архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим среды выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** `internal/domains/profile` (6 Go-файлов, 18 маршрутов mux) + `internal/domains/security` (вспомогательный обработчик учётной записи API-ключа `GET /api/client/account`)
- **Устаревший манифест PHP-плагина (`modules/profile/module.json`):** объявляет провайдер `Novus\Modules\Profile\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполнения функционирует строго на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Меню пользователя (`route: /profile`, `icon: user`, `label: user_menu.profile`)
- **Зависимости:** `users` (>=1.0.0)

## Замечания по архитектуре среды выполнения

- Обслуживает 14 маршрутов `/api/profile*` и 3 маршрута `/api/client/account/ssh-keys*` в `internal/domains/profile`.
- Сводка учётной записи по API-ключу (`GET /api/client/account`) находится рядом с `/api/auth/api-keys*` в `internal/domains/security/delivery/http/api_keys.go`.
- Загружаемые аватары безопасно сохраняются за пределами корневых каталогов веб-сервера и отдаются через `/api/profile/avatar/`.
- Отвязка социальной учётной записи отклоняется, если это последний оставшийся способ входа пользователя, чтобы предотвратить самоблокировку.

## Переменные окружения, влияющие на модуль

- Обязательные переменные окружения, специфичные для этого модуля, отсутствуют.

## Структура исходного кода (`modules/profile/`)

| Уровень | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 6 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 8 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика агента хоста находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор находится в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматизированных тестов в этом репозитории модуля |

## Известные особенности и ограничения

- Маршрут `/api/client/account` отнесён к срезу OpenAPI модуля `security` (владелец — `security/delivery/http/api_keys.go`), тогда как пути SSH-ключей `/api/client/account/ssh-keys*` принадлежат модулю `profile`.
