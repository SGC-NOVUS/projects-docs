---
id: module-novus-id-architecture
cluster: novus-os
category: modules-modules-novus-id
order: 30
status: active-standalone
version: 1.1.0
title: "NOVUS•ID SSO та OIDC-провайдер — архітектура"
description: "Належність до Go Control-Plane, шлях виконання на агенті, межі даних та примітки щодо середовища виконання для модуля novus-id."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/architecture.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO та OIDC-провайдер — архітектура

> **Статус:** Активний (автономний Go-бінарник `novus-id` + `novusidadmin`) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** `internal/domains/novusid` (24 Go-файли, 80 маршрутів mux в автономному `cmd/novus-id`) + `internal/domains/novusidadmin` (10 Go-файлів, 25 маршрутів mux у `novus-panel`)
- **Застарілий маніфест плагіна PHP (`modules/novus-id/module.json`):** оголошує провайдера `Novus\Modules\NovusId\ServiceProvider` та `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконується суворо на Go (`novus-panel` / `novus-id`).
- **Слот інтерфейсу:** Бічна панель (`route: /sso`, `icon: key-round`, `order: 13`, `label: sidebar.novus_id`)
- **Залежності:** Немає

## Примітки щодо архітектури середовища виконання

- Працює як ізольований Go-бінарник (`novus-id.service`, користувач `novus_id`), прив'язаний суворо до loopback (`127.0.0.1:18086`) за Nginx (`https://id.domain.com`). Nginx повертає `404` на зовнішній запит до `/health`.
- Підписує токени OIDC ключем RSA-2048 PKCS#8 `/etc/novus/id-go/active.pem` (`0600 novus_id:novus_id`); підтримує ротацію без простою через `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS`.
- Роль бази даних `novus_id` має права **лише SELECT** на `oauth_clients`; CRUD-операції самообслуговування для OAuth2-застосунків (міграція `0082`) виконуються через чотири функції PostgreSQL `SECURITY DEFINER`, які перевіряють `owner_user_id`, `is_trusted = false` і квоту **10** (`oauth_app_limit_reached`).
- `novus-panel` надає `/api/novusid/admin/*` (19 маршрутів, включно з налаштуванням TLS/Nginx для NOVUS•ID в один клік `2674232`) і `/api/sso/*` (6 маршрутів) через `internal/domains/novusidadmin`.
- Єдиний модуль з автоматичним smoke-тестом (`tests/frontend-smoke.mjs`, Playwright).

## Змінні середовища, що впливають на цей модуль

- `NOVUS_ID_HTTP_ADDR` (обов'язковий loopback `127.0.0.1:18086`)
- `NOVUS_ID_POSTGRES_DSN` (`novus_id`)
- `NOVUS_ID_ISSUER`
- `NOVUS_ID_SIGNER_FILE`
- `NOVUS_ID_PASSKEY_ORIGIN`
- `NOVUS_ID_REGISTRATION_ENABLED`
- `NOVUS_ID_RETIRED_JWKS_FILE`
- `NOVUS_ID_RETIRED_PUBLIC_KEYS`

## Структура дерева вихідного коду (`modules/novus-id/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 37 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 13 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 2 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 1 | Файли автоматичних тестів у цьому репозиторії модуля |

## Відомі обмеження

- В архіві релізу `releases/novus-id/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі зазначена версія `1.0.0`.
- Вкладений застарілий маніфест `src/Backend/Modules/NovusId/module.json` досі оголошує `version: 0.1.0` (`beta`).
- Між `src/Backend/Modules/NovusId/Resources/js/` та `src/Frontend/NovusId/` існують дубльовані компоненти Vue.
- Імена дозволів у `module.json` використовують синтаксис із двокрапкою (`auth:login`, `auth:users:read`, `auth:sessions:write`) замість `platform.*`.
