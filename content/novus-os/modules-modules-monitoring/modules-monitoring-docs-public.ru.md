---
id: module-monitoring-public
cluster: novus-os
category: modules-modules-monitoring
order: 20
status: active
version: 1.0.0
title: "Мониторинг, проверки и публичные страницы статуса — публичная сводка"
description: "Планирует многопротокольные проверки доступности (`http`, `tcp`, `ping`, `dns`, `a2s`), выполняемые сопряжёнными узлами `novus-agent`, отслеживает историю проверок и ряды телеметрии, обслуживает публичные..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/public.en.md
managed_by: sync_private_docs
---
# Мониторинг, проверки и публичные страницы статуса

- **ID модуля:** `monitoring`
- **Статус:** Активен (Go Control-Plane)
- **Версия:** `1.0.0` (реестр: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 21 путь (21 операция)

## Краткое описание

Планирует многопротокольные проверки доступности (`http`, `tcp`, `ping`, `dns`, `a2s`), выполняемые сопряжёнными узлами `novus-agent`, отслеживает историю проверок и ряды телеметрии, обслуживает публичные страницы статуса и встраиваемые виджеты SVG/JS/iframe, а также координирует опциональные расчётные циклы WAN-трафика.

## Возможности

- Операции CRUD для целей мониторинга (`/api/monitoring/targets*`), запуск разовых проверок (`/probe`), принудительный запуск тактов планировщика (`/tick`) и просмотр истории/рядов телеметрии (`/history`, `/telemetry/series`).
- Управление публичными страницами статуса (`/public-page/default`, `/status-pages`, `/status-pages/save`), публикация инцидентов статуса (`/status-pages/incidents/publish`) и генерация ИИ-сводок об инцидентах (`/status-pages/incidents/ai-report`).
- Обслуживание публичных виджетов (`/api/v1/public/monitoring/{page_uuid}`: сводка, `badge.svg`, `frame`, `widget.js`).
- Обслуживание кэшированных миниатюр игровых карт (`/api/maps/thumb/{map}`, `/cache/map_thumbs/{map}`).

## Текущие ограничения и особенности

- В `registry/index.json` присутствует устаревший конфликт `slots.sidebar.order: 2` с модулем `ims` (на диске у `ims` значение `1`, а у `monitoring` — `2`).
- Упоминания InfluxDB в устаревшем PHP-файле `InfluxTelemetryService.php` неактуальны — активный мониторинг на Go хранит данные в PostgreSQL 18.

## Разрешения

- `platform.monitoring.read`
