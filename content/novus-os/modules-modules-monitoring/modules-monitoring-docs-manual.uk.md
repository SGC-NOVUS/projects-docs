---
id: module-monitoring-manual
cluster: novus-os
category: modules-modules-monitoring
order: 40
status: active
version: 1.0.0
title: "Моніторинг, перевірки та публічні сторінки статусу — посібник користувача та оператора"
description: Дозволи, покрокові робочі процеси експлуатації, змінні конфігурації та усунення несправностей для модуля monitoring.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/manual.md
managed_by: sync_private_docs
---
# Моніторинг, перевірки та публічні сторінки статусу — посібник користувача та оператора

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `monitoring` · **Версія:** `1.0.0`

## 1. Огляд

Планує багатопротокольні перевірки працездатності (`http`, `tcp`, `ping`, `dns`, `a2s`), які виконуються спарованими вузлами `novus-agent`, відстежує історію перевірок і ряди телеметрії, обслуговує публічні сторінки статусу та вбудовувані віджети SVG/JS/iframe, а також координує необов'язкові цикли обліку трафіку WAN.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.monitoring.read`
- `platform.incident.manage` (для операцій зміни/сторінок статусу)

> **Примітка про початкове заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує жодних прямих додаткових дозволів**, доки адміністратор явно не призначить права `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.monitoring.read`

Чутливі операції зміни стану можуть повертати HTTP **`423 step_up_required`**, запитуючи свіжу перевірку TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес експлуатації

1. **Створення цілі:** відкрийте **Overview -> Monitoring -> Add Target**. Виберіть тип перевірки (`http`, `tcp`, `ping`, `dns` або `a2s`), цільовий ендпоінт, інтервал і тайм-аут (`500–30,000 ms`).
2. **Налаштування перевірок тверджень (assertions):** для `http` задайте очікуваний статус (`2xx`, `200,204`), перевірку TLS, необов'язковий підрядок або регулярний вираз тіла відповіді. Для `tcp` увімкніть TLS або перевірку банера. Для `dns` укажіть очікуваний тип і значення запису. Для `a2s` виберіть `info`, `player` або `rules`.
3. **Негайний тест:** запустіть **Probe Now** (`/api/monitoring/probe`) і перевірте значення `ok`, `latency_ms` та `status_code`.
4. **Публікація сторінки статусу (необов'язково):** налаштуйте метадані публічної сторінки статусу та вставте повернений фрагмент `badge.svg` або `widget.js` на зовнішній ресурс.

## 4. Змінні середовища та елементи керування виконанням

- `NOVUS_NETWORK_CYCLE_AGENT_IDS`
- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` (на агенті, за замовчуванням `/`)

## 5. Активні ендпоінти Control-Plane (21 шлях)

Повні схеми запитів і відповідей, а також визначення компонентів див. у [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `GET` | `/api/maps/thumb/{map}` | GET /api/maps/thumb/{map} |
| `GET` | `/api/monitoring/history` | GET /api/monitoring/history |
| `POST` | `/api/monitoring/probe` | POST /api/monitoring/probe |
| `GET` | `/api/monitoring/public-page/default` | GET /api/monitoring/public-page/default |
| `GET` | `/api/monitoring/status-pages` | GET /api/monitoring/status-pages |
| `POST` | `/api/monitoring/status-pages/incidents/ai-report` | POST /api/monitoring/status-pages/incidents/ai-report |
| `POST` | `/api/monitoring/status-pages/incidents/publish` | POST /api/monitoring/status-pages/incidents/publish |
| `POST` | `/api/monitoring/status-pages/save` | POST /api/monitoring/status-pages/save |
| `GET` | `/api/monitoring/target` | GET /api/monitoring/target |
| `GET` | `/api/monitoring/targets` | GET /api/monitoring/targets |
| `POST` | `/api/monitoring/targets/create` | POST /api/monitoring/targets/create |
| `POST` | `/api/monitoring/targets/delete` | POST /api/monitoring/targets/delete |
| `POST` | `/api/monitoring/targets/update` | POST /api/monitoring/targets/update |
| `GET` | `/api/monitoring/telemetry/series` | GET /api/monitoring/telemetry/series |
| `POST` | `/api/monitoring/tick` | POST /api/monitoring/tick |
| `GET` | `/api/v1/public/monitoring/{page_uuid}` | Отримання корисних даних публічної сторінки статусу моніторингу |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget.js` | Отримання скрипта вебкомпонента для вбудовування віджета статусу |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/badge.svg` | Відтворення вбудовуваного значка статусу моніторингу (SVG) |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/frame` | Відтворення оболонки віджета моніторингу для iframe |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/summary` | Отримання зведених корисних даних вбудовуваного віджета моніторингу |
| `GET` | `/cache/map_thumbs/{map}` | GET /cache/map_thumbs/{map} |

## 6. Усунення несправностей

| Симптом / помилка | Вирішення |
| --- | --- |
| Помилка `unsupported_kind` | Ціль використовує тип поза списком `http`, `tcp`, `ping`, `dns`, `a2s` (примітка: `docker` не підтримується в `panel_command_worker`). |
| Перевірка ICMP `ping` завершується збоєм на вузлі | Переконайтеся, що бінарний файл `ping` установлено, а можливості (capabilities) ICMP / параметри sysctl дозволяють його виконання для `novus-agent`. |
| Історія телеметрії не записується | Перевірте, що працює `monitor_tick` (`journalctl -u novus-panel`), а цільовий агент перебуває у статусі `online`. |
| Графіки циклів WAN залишаються порожніми | Заповніть `NOVUS_NETWORK_CYCLE_AGENT_IDS` ідентифікаторами UUIDv7 цільових вузлів і перезапустіть `novus-panel`. |

## 7. Відомі застереження

- У `registry/index.json` наявний застарілий конфлікт `slots.sidebar.order: 2` з `ims` (на диску `ims` має значення `1`, а `monitoring` — `2`).
- Посилання на InfluxDB у застарілому PHP-файлі `InfluxTelemetryService.php` неактуальні — активний моніторинг на Go зберігає дані в PostgreSQL 18.

## 8. Пов'язані посібники

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
