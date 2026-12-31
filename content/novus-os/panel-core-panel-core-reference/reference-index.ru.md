---
id: panel-core-reference-index
cluster: novus-os
category: panel-core-panel-core-reference
order: 1
status: active
version: 0.12.1-dev
title: Указатель технического справочника
description: Авторитетный технический справочник по CLI novus-panel и novus-id, переменным
  окружения, фоновым обработчикам, схеме и миграциям PostgreSQL 18, фронтенду/i18n
  и контрактам API.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/index.md
managed_by: sync_private_docs
---
# Указатель технического справочника

Каждая таблица в этом разделе проверена непосредственно по `panel-core` (`branch GO`, `0dc36c7`).

| Справочник | Содержание |
| --- | --- |
| [Справочник CLI](cli.md) | Все флаги и подкоманды для `novus-panel` и `novus-id` |
| [Переменные окружения](environment-variables.md) | Полная конфигурация среды выполнения Go для `novus-panel` и `novus-id` |
| [Фоновые обработчики](background-workers.md) | Все 14 постоянно работающих и 2 условные горутины в `novus-panel` |
| [PostgreSQL 18 и миграции](database-migrations.md) | 3 базы данных, 83 SQL-файла (`0001`–`0082`), примечание о дублирующемся `0024_`, функции `SECURITY DEFINER` |
| [Фронтенд, темы и i18n](frontend-and-i18n.md) | Стек Vue 3.5 / Vite 8 / Tailwind 4.3, расхождение `themes.css` с `themeCatalog.js`/БД, 5 249 ключей локализации, отложенные модули |
| [Публичная номенклатура и последовательности ID](nomenclature.md) | Двухуровневые счётчики UUIDv7 + монотонные `NID`/`NOD`/`NGP`/`SVC`/`WEB`/`TRX`/`TCK`/`AUD` (`0015`–`0018`) |
| [Аутентификация и OIDC](../api-reference/authentication.md) | Сессии Bearer/cookie, ключи Passkey, TOTP, внешний/собственный OIDC, собственные OAuth2-приложения (`0082`) |
| [Контракт агента gRPC](../api-reference/grpc_agent_contract.md) | 5 сервисов, HMAC/mTLS, статус `NovusFileSystem` |
| [Конечные точки REST](../api-reference/rest_endpoints.md) | Сгруппированная по доменам карта маршрутов (597 `novus-panel` + 80 `novus-id`) |
| [Примеры интеграции](../api-reference/integration_examples.md) | Примеры OIDC/PKCE S256, API-ключей и вебхуков |
| [Спецификация OpenAPI 3.1](../api-reference/openapi_3.1.yaml) | Каноническая схема HTTP, проверяемая командой `audit-go-openapi -strict` |
| [Спецификация WebSocket AsyncAPI](../api/asyncapi.ws.yaml) | Защищённые билетами конечные точки PTY и потоковой передачи |
