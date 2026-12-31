---
id: module-monitoring-index
cluster: novus-os
category: modules-modules-monitoring
order: 10
status: active
version: 1.0.0
title: Мониторинг, пробы и публичные страницы статуса
description: "Планирует многопротокольные проверки доступности (`http`, `tcp`, `ping`, `dns`, `a2s`), выполняемые сопряжёнными узлами `novus-agent`, отслеживает историю проб и ряды телеметрии, обслуживает публичные..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/index.md
managed_by: sync_private_docs
---
# Мониторинг, пробы и публичные страницы статуса

> **Статус:** Активен (Control-Plane на Go) · **ID модуля:** `monitoring` · **Версия на диске:** `1.0.0` · **Версия в реестре:** `1.0.0`

Планирует многопротокольные проверки доступности (`http`, `tcp`, `ping`, `dns`, `a2s`), выполняемые сопряжёнными узлами `novus-agent`, отслеживает историю проб и ряды телеметрии, обслуживает публичные страницы статуса и встраиваемые виджеты SVG/JS/iframe, а также координирует необязательные циклы биллинга трафика WAN.

## Ключевые возможности

- Операции CRUD для целей мониторинга (`/api/monitoring/targets*`), запуск внеплановых проб (`/probe`), принудительный запуск тактов планировщика (`/tick`), просмотр истории и рядов телеметрии (`/history`, `/telemetry/series`).
- Управление публичными страницами статуса (`/public-page/default`, `/status-pages`, `/status-pages/save`), публикация инцидентов статуса (`/status-pages/incidents/publish`) и запуск ИИ-сводок по инцидентам (`/status-pages/incidents/ai-report`).
- Обслуживание публичных виджетов (`/api/v1/public/monitoring/{page_uuid}`: summary, `badge.svg`, `frame`, `widget.js`).
- Выдача кэшированных миниатюр игровых карт (`/api/maps/thumb/{map}`, `/cache/map_thumbs/{map}`).

## Разделы документации

| Документ | Аудитория | Содержание |
| --- | --- | --- |
| [Публичная сводка](public.en.md) | Все пользователи | Краткий публичный обзор, синхронизируемый с порталом документации |
| [Архитектура](architecture.md) | Инженеры / SRE | Владение в Control-Plane на Go, транспорт агента, хранение в БД и границы эксплуатации |
| [Руководство пользователя и оператора](manual.md) | Пользователи / операторы / администраторы | Разрешения, пошаговый рабочий процесс, переменные окружения и устранение неполадок |
| [Техническая спецификация](technical-spec.md) | Разработчики / интеграторы | Проверенные метаданные манифеста, перечень исходных файлов, все 21 активный маршрут и статус упаковки |
| [Срез OpenAPI 3.1](openapi.yaml) | Интеграторы | Машиночитаемый контракт (21 путь, 21 операция, извлечённые из `panel-core`) |

## Связанная документация платформы

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
