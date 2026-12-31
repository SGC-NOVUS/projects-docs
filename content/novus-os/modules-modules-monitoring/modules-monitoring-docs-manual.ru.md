---
id: module-monitoring-manual
cluster: novus-os
category: modules-modules-monitoring
order: 40
status: active
version: 1.0.0
title: "Мониторинг, проверки и публичные страницы статуса — руководство пользователя и оператора"
description: Разрешения, пошаговые рабочие процессы эксплуатации, переменные конфигурации и устранение неполадок для модуля monitoring.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/manual.md
managed_by: sync_private_docs
---
# Мониторинг, проверки и публичные страницы статуса — руководство пользователя и оператора

> **Статус:** Активный (Go Control-Plane) · **ID модуля:** `monitoring` · **Версия:** `1.0.0`

## 1. Обзор

Планирует многопротокольные проверки работоспособности (`http`, `tcp`, `ping`, `dns`, `a2s`), выполняемые сопряжёнными узлами `novus-agent`, отслеживает историю проверок и ряды телеметрии, обслуживает публичные страницы статуса и встраиваемые виджеты SVG/JS/iframe, а также координирует необязательные циклы учёта трафика WAN.

## 2. Требуемые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.monitoring.read`
- `platform.incident.manage` (для операций изменения/страниц статуса)

> **Примечание о начальном заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает никаких дополнительных прямых прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.monitoring.read`

Критические операции изменения состояния могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повтором запроса.

## 3. Пошаговый рабочий процесс эксплуатации

1. **Создание цели:** откройте **Overview -> Monitoring -> Add Target**. Выберите тип проверки (`http`, `tcp`, `ping`, `dns` или `a2s`), целевой эндпоинт, интервал и тайм-аут (`500–30,000 ms`).
2. **Настройка проверок утверждений (assertions):** для `http` задайте ожидаемый статус (`2xx`, `200,204`), проверку TLS, необязательную подстроку или регулярное выражение тела ответа. Для `tcp` включите TLS или проверку баннера. Для `dns` укажите ожидаемый тип и значение записи. Для `a2s` выберите `info`, `player` или `rules`.
3. **Немедленный тест:** запустите **Probe Now** (`/api/monitoring/probe`) и проверьте значения `ok`, `latency_ms` и `status_code`.
4. **Публикация страницы статуса (необязательно):** настройте метаданные публичной страницы статуса и вставьте возвращённый фрагмент `badge.svg` или `widget.js` на внешний ресурс.

## 4. Переменные среды и элементы управления выполнением

- `NOVUS_NETWORK_CYCLE_AGENT_IDS`
- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` (на агенте, по умолчанию `/`)

## 5. Активные эндпоинты Control-Plane (21 путь)

Полные схемы запросов и ответов, а также определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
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
| `GET` | `/api/v1/public/monitoring/{page_uuid}` | Получение полезных данных публичной страницы статуса мониторинга |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget.js` | Получение скрипта веб-компонента для встраивания виджета статуса |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/badge.svg` | Отрисовка встраиваемого значка статуса мониторинга (SVG) |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/frame` | Отрисовка оболочки виджета мониторинга для iframe |
| `GET` | `/api/v1/public/monitoring/{page_uuid}/widget/summary` | Получение сводных полезных данных встраиваемого виджета мониторинга |
| `GET` | `/cache/map_thumbs/{map}` | GET /cache/map_thumbs/{map} |

## 6. Устранение неполадок

| Симптом / ошибка | Решение |
| --- | --- |
| Ошибка `unsupported_kind` | Цель использует тип вне списка `http`, `tcp`, `ping`, `dns`, `a2s` (примечание: `docker` не поддерживается в `panel_command_worker`). |
| Проверка ICMP `ping` завершается сбоем на узле | Убедитесь, что бинарный файл `ping` установлен, а возможности (capabilities) ICMP / параметры sysctl разрешают его выполнение для `novus-agent`. |
| История телеметрии не записывается | Проверьте, что работает `monitor_tick` (`journalctl -u novus-panel`), а целевой агент находится в статусе `online`. |
| Графики циклов WAN остаются пустыми | Заполните `NOVUS_NETWORK_CYCLE_AGENT_IDS` идентификаторами UUIDv7 целевых узлов и перезапустите `novus-panel`. |

## 7. Известные оговорки

- В `registry/index.json` имеется устаревший конфликт `slots.sidebar.order: 2` с `ims` (на диске у `ims` значение `1`, а у `monitoring` — `2`).
- Упоминания InfluxDB в устаревшем PHP-файле `InfluxTelemetryService.php` неактуальны — активный мониторинг на Go хранит данные в PostgreSQL 18.

## 8. Связанные руководства

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
