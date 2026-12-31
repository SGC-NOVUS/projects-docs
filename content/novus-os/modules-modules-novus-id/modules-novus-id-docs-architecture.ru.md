---
id: module-novus-id-architecture
cluster: novus-os
category: modules-modules-novus-id
order: 30
status: active-standalone
version: 1.1.0
title: "NOVUS•ID SSO и OIDC-провайдер — архитектура"
description: "Принадлежность к Go Control-Plane, путь выполнения на агенте, границы данных и примечания по среде выполнения для модуля novus-id."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/architecture.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO и OIDC-провайдер — архитектура

> **Статус:** Активен (автономный Go-бинарник `novus-id` + `novusidadmin`) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** `internal/domains/novusid` (24 Go-файла, 80 маршрутов mux в автономном `cmd/novus-id`) + `internal/domains/novusidadmin` (10 Go-файлов, 25 маршрутов mux в `novus-panel`)
- **Устаревший манифест плагина PHP (`modules/novus-id/module.json`):** объявляет провайдера `Novus\Modules\NovusId\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполняется строго на Go (`novus-panel` / `novus-id`).
- **Слот интерфейса:** Боковая панель (`route: /sso`, `icon: key-round`, `order: 13`, `label: sidebar.novus_id`)
- **Зависимости:** Нет

## Примечания по архитектуре среды выполнения

- Работает как изолированный Go-бинарник (`novus-id.service`, пользователь `novus_id`), привязанный строго к loopback (`127.0.0.1:18086`) за Nginx (`https://id.domain.com`). Nginx возвращает `404` при внешнем запросе к `/health`.
- Подписывает токены OIDC ключом RSA-2048 PKCS#8 `/etc/novus/id-go/active.pem` (`0600 novus_id:novus_id`); поддерживает ротацию без простоя через `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS`.
- Роль базы данных `novus_id` имеет права **только SELECT** на `oauth_clients`; CRUD-операции самообслуживания для OAuth2-приложений (миграция `0082`) выполняются через четыре функции PostgreSQL `SECURITY DEFINER`, проверяющие `owner_user_id`, `is_trusted = false` и квоту **10** (`oauth_app_limit_reached`).
- `novus-panel` предоставляет `/api/novusid/admin/*` (19 маршрутов, включая настройку TLS/Nginx для NOVUS•ID в один клик `2674232`) и `/api/sso/*` (6 маршрутов) через `internal/domains/novusidadmin`.
- Единственный модуль с автоматическим smoke-тестом (`tests/frontend-smoke.mjs`, Playwright).

## Переменные окружения, влияющие на этот модуль

- `NOVUS_ID_HTTP_ADDR` (обязателен loopback `127.0.0.1:18086`)
- `NOVUS_ID_POSTGRES_DSN` (`novus_id`)
- `NOVUS_ID_ISSUER`
- `NOVUS_ID_SIGNER_FILE`
- `NOVUS_ID_PASSKEY_ORIGIN`
- `NOVUS_ID_REGISTRATION_ENABLED`
- `NOVUS_ID_RETIRED_JWKS_FILE`
- `NOVUS_ID_RETIRED_PUBLIC_KEYS`

## Структура дерева исходного кода (`modules/novus-id/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 37 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 13 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 2 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 1 | Файлы автоматических тестов в этом репозитории модуля |

## Известные ограничения

- В архиве релиза `releases/novus-id/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` всё ещё указана версия `1.0.0`.
- Вложенный устаревший манифест `src/Backend/Modules/NovusId/module.json` всё ещё объявляет `version: 0.1.0` (`beta`).
- Между `src/Backend/Modules/NovusId/Resources/js/` и `src/Frontend/NovusId/` существуют дублирующиеся компоненты Vue.
- Имена разрешений в `module.json` используют синтаксис с двоеточием (`auth:login`, `auth:users:read`, `auth:sessions:write`) вместо `platform.*`.
