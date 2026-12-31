---
id: module-monitoring-index
cluster: novus-os
category: modules-modules-monitoring
order: 10
status: active
version: 1.0.0
title: Моніторинг, проби та публічні сторінки статусу
description: "Планує багатопротокольні перевірки доступності (`http`, `tcp`, `ping`, `dns`, `a2s`), які виконуються сполученими вузлами `novus-agent`, відстежує історію проб і ряди телеметрії, обслуговує публічні..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/index.md
managed_by: sync_private_docs
---
# Моніторинг, проби та публічні сторінки статусу

> **Статус:** Активний (Control-Plane на Go) · **ID модуля:** `monitoring` · **Версія на диску:** `1.0.0` · **Версія в реєстрі:** `1.0.0`

Планує багатопротокольні перевірки доступності (`http`, `tcp`, `ping`, `dns`, `a2s`), які виконуються сполученими вузлами `novus-agent`, відстежує історію проб і ряди телеметрії, обслуговує публічні сторінки статусу та вбудовувані віджети SVG/JS/iframe, а також координує необов’язкові цикли білінгу трафіку WAN.

## Ключові можливості

- Операції CRUD для цілей моніторингу (`/api/monitoring/targets*`), запуск позапланових проб (`/probe`), примусовий запуск тактів планувальника (`/tick`), перегляд історії та рядів телеметрії (`/history`, `/telemetry/series`).
- Керування публічними сторінками статусу (`/public-page/default`, `/status-pages`, `/status-pages/save`), публікація інцидентів статусу (`/status-pages/incidents/publish`) і запуск ШІ-зведень щодо інцидентів (`/status-pages/incidents/ai-report`).
- Обслуговування публічних віджетів (`/api/v1/public/monitoring/{page_uuid}`: summary, `badge.svg`, `frame`, `widget.js`).
- Видача кешованих мініатюр ігрових карт (`/api/maps/thumb/{map}`, `/cache/map_thumbs/{map}`).

## Розділи документації

| Документ | Аудиторія | Зміст |
| --- | --- | --- |
| [Публічне зведення](public.en.md) | Усі користувачі | Стислий публічний огляд, що синхронізується з порталом документації |
| [Архітектура](architecture.md) | Інженери / SRE | Володіння в Control-Plane на Go, транспорт агента, зберігання в БД і межі експлуатації |
| [Посібник користувача й оператора](manual.md) | Користувачі / оператори / адміністратори | Дозволи, покроковий робочий процес, змінні середовища та усунення несправностей |
| [Технічна специфікація](technical-spec.md) | Розробники / інтегратори | Перевірені метадані маніфесту, перелік вихідних файлів, усі 21 активний маршрут і статус пакування |
| [Зріз OpenAPI 3.1](openapi.yaml) | Інтегратори | Машиночитаний контракт (21 шлях, 21 операція, витягнуті з `panel-core`) |

## Пов’язана документація платформи

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
