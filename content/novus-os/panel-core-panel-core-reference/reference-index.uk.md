---
id: panel-core-reference-index
cluster: novus-os
category: panel-core-panel-core-reference
order: 1
status: active
version: 0.12.1-dev
title: Покажчик технічного довідника
description: Авторитетний технічний довідник щодо CLI novus-panel і novus-id, змінних
  середовища, фонових обробників, схеми й міграцій PostgreSQL 18, фронтенду/i18n
  та контрактів API.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/index.md
managed_by: sync_private_docs
---
# Покажчик технічного довідника

Кожна таблиця в цьому розділі перевірена безпосередньо за `panel-core` (`branch GO`, `0dc36c7`).

| Довідник | Зміст |
| --- | --- |
| [Довідник CLI](cli.md) | Усі прапорці та підкоманди для `novus-panel` і `novus-id` |
| [Змінні середовища](environment-variables.md) | Повна конфігурація середовища виконання Go для `novus-panel` і `novus-id` |
| [Фонові обробники](background-workers.md) | Усі 14 постійно запущених і 2 умовні горутини в `novus-panel` |
| [PostgreSQL 18 та міграції](database-migrations.md) | 3 бази даних, 83 SQL-файли (`0001`–`0082`), примітка про дублікат `0024_`, функції `SECURITY DEFINER` |
| [Фронтенд, теми та i18n](frontend-and-i18n.md) | Стек Vue 3.5 / Vite 8 / Tailwind 4.3, розбіжність `themes.css` із `themeCatalog.js`/БД, 5 249 ключів локалізації, відкладені модулі |
| [Публічна номенклатура та послідовності ID](nomenclature.md) | Дворівневі лічильники UUIDv7 + монотонні `NID`/`NOD`/`NGP`/`SVC`/`WEB`/`TRX`/`TCK`/`AUD` (`0015`–`0018`) |
| [Аутентифікація та OIDC](../api-reference/authentication.md) | Сесії Bearer/cookie, ключі Passkey, TOTP, зовнішній/власний OIDC, власні OAuth2-застосунки (`0082`) |
| [Контракт агента gRPC](../api-reference/grpc_agent_contract.md) | 5 сервісів, HMAC/mTLS, стан `NovusFileSystem` |
| [Кінцеві точки REST](../api-reference/rest_endpoints.md) | Згрупована за доменами мапа маршрутів (597 `novus-panel` + 80 `novus-id`) |
| [Приклади інтеграції](../api-reference/integration_examples.md) | Приклади OIDC/PKCE S256, API-ключів і вебхуків |
| [Специфікація OpenAPI 3.1](../api-reference/openapi_3.1.yaml) | Канонічна схема HTTP, що перевіряється командою `audit-go-openapi -strict` |
| [Специфікація WebSocket AsyncAPI](../api/asyncapi.ws.yaml) | Захищені квитками кінцеві точки PTY та потокового передавання |
