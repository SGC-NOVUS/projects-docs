---
id: module-settings-index
cluster: novus-os
category: modules-modules-settings
order: 10
status: active
version: 1.1.0
title: "Настройки платформы, брендинг, номенклатура и интеграции"
description: "Центральный модуль конфигурации Control-Plane, охватывающий базовые настройки (Core), брендинг и темы (`branding-assets/{slot}`), каноническую номенклатуру идентификаторов (`NID`, `NOD`, `NGP`, `SVC`, `WEB`,..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/index.md
managed_by: sync_private_docs
translation_status: translated
---
# Настройки платформы, брендинг, номенклатура и интеграции

> **Статус:** Активен (Control-Plane Go · `matrices` отложены до v1.1) · **ID модуля:** `settings` · **Версия на диске:** `1.1.0` · **Версия в реестре:** `1.0.0`

Центральный модуль конфигурации Control-Plane, охватывающий базовые настройки (Core), брендинг и темы (`branding-assets/{slot}`), каноническую номенклатуру идентификаторов (`NID`, `NOD`, `NGP`, `SVC`, `WEB`, `TRX`, `TCK`, `AUD` и др., поддерживаемые монотонными общими/индивидуальными счётчиками PostgreSQL 18), хранилище интеграций Integrations Vault (Cloudflare, SMTP, Telegram, AI), вебхуки и справочные параметры (Reference Options).

## Ключевые возможности

- Чтение и обновление базовых настроек (`/api/settings/*`), справочных параметров (`/api/ref-options`) и вебхуков (`/api/webhooks*`).
- Управление текстом брендинга, шаблоном заголовка, загрузкой логотипа и обслуживаемыми ресурсами (`/api/branding*`, `GET /branding-assets/{slot}`).
- Настройка общих и потиповых счётчиков ID, префиксов, заполнения нулями (padding), диапазонов шага, предпросмотра и сброса (`/api/nomenclature*`, `/api/settings/nomenclature*`, `/api/instances/next-id`).
- Управление зашифрованными секретами интеграций (`/api/integrations/*`: Cloudflare DNS, SMTP, Telegram, опциональные эндпоинты ИИ).

## Разделы документации

| Документ | Аудитория | Содержание |
| --- | --- | --- |
| [Публичное резюме](public.en.md) | Все пользователи | Краткий публичный обзор, синхронизируемый с порталом документации |
| [Архитектура](architecture.md) | Инженеры / SRE | Принадлежность Go Control-Plane, транспорт агента, хранение в БД и эксплуатационные границы |
| [Руководство пользователя и оператора](manual.md) | Пользователи / Операторы / Администраторы | Разрешения, пошаговый рабочий процесс, переменные окружения и устранение неполадок |
| [Техническая спецификация](technical-spec.md) | Разработчики / Интеграторы | Подтверждённые метаданные манифеста, перечень исходных файлов, все 40 активных маршрутов и статус упаковки |
| [Срез OpenAPI 3.1](openapi.yaml) | Интеграторы | Машиночитаемый контракт (40 путей, 40 операций, извлечённых из `panel-core`) |

## Связанная документация платформы

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/frontend-and-i18n.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
