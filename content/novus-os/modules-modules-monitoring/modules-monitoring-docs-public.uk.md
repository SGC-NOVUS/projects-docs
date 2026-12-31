---
id: module-monitoring-public
cluster: novus-os
category: modules-modules-monitoring
order: 20
status: active
version: 1.0.0
title: "Моніторинг, перевірки та публічні сторінки статусу — публічне зведення"
description: "Планує багатопротокольні перевірки доступності (`http`, `tcp`, `ping`, `dns`, `a2s`), що виконуються сполученими вузлами `novus-agent`, відстежує історію перевірок і ряди телеметрії, обслуговує публічні..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/public.en.md
managed_by: sync_private_docs
---
# Моніторинг, перевірки та публічні сторінки статусу

- **ID модуля:** `monitoring`
- **Статус:** Активний (Go Control-Plane)
- **Версія:** `1.0.0` (реєстр: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 21 шлях (21 операція)

## Стислий опис

Планує багатопротокольні перевірки доступності (`http`, `tcp`, `ping`, `dns`, `a2s`), що виконуються сполученими вузлами `novus-agent`, відстежує історію перевірок і ряди телеметрії, обслуговує публічні сторінки статусу та вбудовувані віджети SVG/JS/iframe, а також координує опціональні розрахункові цикли WAN-трафіку.

## Можливості

- Операції CRUD для цілей моніторингу (`/api/monitoring/targets*`), запуск разових перевірок (`/probe`), примусовий запуск тактів планувальника (`/tick`) і перегляд історії/рядів телеметрії (`/history`, `/telemetry/series`).
- Керування публічними сторінками статусу (`/public-page/default`, `/status-pages`, `/status-pages/save`), публікація інцидентів статусу (`/status-pages/incidents/publish`) і генерування ШІ-зведень про інциденти (`/status-pages/incidents/ai-report`).
- Обслуговування публічних віджетів (`/api/v1/public/monitoring/{page_uuid}`: зведення, `badge.svg`, `frame`, `widget.js`).
- Обслуговування кешованих мініатюр ігрових мап (`/api/maps/thumb/{map}`, `/cache/map_thumbs/{map}`).

## Поточні обмеження та застереження

- У `registry/index.json` наявний застарілий конфлікт `slots.sidebar.order: 2` із модулем `ims` (на диску в `ims` значення `1`, а в `monitoring` — `2`).
- Згадки InfluxDB у застарілому PHP-файлі `InfluxTelemetryService.php` неактуальні — активний моніторинг на Go зберігає дані в PostgreSQL 18.

## Дозволи

- `platform.monitoring.read`
