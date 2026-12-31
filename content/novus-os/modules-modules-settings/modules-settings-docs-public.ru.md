---
id: module-settings-public
cluster: novus-os
category: modules-modules-settings
order: 20
status: active
version: 1.1.0
title: Настройки платформы, брендинг, номенклатура и интеграции — публичная сводка
description: 'Центральный модуль конфигурации Control-Plane: базовые настройки, брендинг и темы (`branding-assets/{slot}`), каноническая номенклатура ID (`NID`, `NOD`, `NGP`, `SVC`, `WEB`,...'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/public.en.md
managed_by: sync_private_docs
---
# Настройки платформы, брендинг, номенклатура и интеграции

- **ID модуля:** `settings`
- **Статус:** Активен (Go Control-Plane · `matrices` отложено до v1.1)
- **Версия:** `1.1.0` (реестр: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 40 путей (40 операций)

## Сводка

Центральный модуль конфигурации Control-Plane, охватывающий базовые настройки (Core), брендинг и темы (`branding-assets/{slot}`), каноническую номенклатуру ID (`NID`, `NOD`, `NGP`, `SVC`, `WEB`, `TRX`, `TCK`, `AUD` и др. на базе монотонных общих и индивидуальных счётчиков PostgreSQL 18), хранилище интеграций (Cloudflare, SMTP, Telegram, AI), вебхуки и справочные опции.

## Возможности

- Чтение и обновление базовых настроек (`/api/settings/*`), справочных опций (`/api/ref-options`) и вебхуков (`/api/webhooks*`).
- Управление текстом брендинга, шаблоном заголовка, загрузкой логотипа и раздаваемыми ресурсами (`/api/branding*`, `GET /branding-assets/{slot}`).
- Настройка общих и потиповых счётчиков ID, префиксов, дополнения нулями, диапазонов шага, предпросмотров и сбросов (`/api/nomenclature*`, `/api/settings/nomenclature*`, `/api/instances/next-id`).
- Управление зашифрованными секретами интеграций (`/api/integrations/*`: Cloudflare DNS, SMTP, Telegram, необязательные эндпоинты AI).

## Текущие ограничения и примечания

- В архиве релиза `releases/settings/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` по-прежнему указана версия `1.0.0`.
- Маршруты `/api/matrices*` из устаревшего `api_settings.php` отложены до v1.1 (`0` путей OpenAPI).

## Разрешения

- `platform.settings.read`
- `platform.settings.manage`
