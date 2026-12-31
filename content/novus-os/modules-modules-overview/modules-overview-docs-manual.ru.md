---
id: module-overview-manual
cluster: novus-os
category: modules-modules-overview
order: 40
status: active
version: 1.0.0
title: "Обзор и системная панель управления — руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы эксплуатации, переменные конфигурации и устранение неполадок для модуля overview."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/manual.md
managed_by: sync_private_docs
translation_status: translated
---
# Обзор и системная панель управления — руководство пользователя и оператора

> **Статус:** Активен (Control-Plane Go) · **ID модуля:** `overview` · **Версия:** `1.0.0`

## 1. Обзор

Основная стартовая панель управления, отображающая состояние выбранного узла, телеметрию CPU/RAM/диска, количество запущенных контейнеров и веб-сайтов, уведомления, ленту задач, проверки обновлений ОС, помощники установки Docker и защищённые действия обслуживания хоста.

## 2. Требуемые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `access.dashboard.view`
- `platform.dashboard.view`

> **Примечание о заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Строки, объявленные в устаревшем `module.json`

- `platform.dashboard.read`

Критические операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая повторное подтверждение TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс эксплуатации

1. **Выберите контекст узла:** Используйте селектор узлов в верхней панели инструментов для переключения между локальными и сопряжёнными удалёнными узлами.
2. **Просмотрите ключевые показатели и оповещения:** Проверьте использование CPU, RAM и диска (точка монтирования по умолчанию `/`), соотношение запущенных и остановленных экземпляров, а также непрочитанные уведомления.
3. **Разберите обновления и проблемы:** Переходите по быстрым ссылкам в разделы **Узлы**, **Мониторинг** или **Резервные копии**, если на какой-либо карточке отображаются предупреждения или состояние `offline`.

## 4. Переменные окружения и управление средой выполнения

- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` *(на `novus-agent`, по умолчанию `/`)*

## 5. Активные эндпоинты Control-Plane (22 пути)

Полные схемы запросов и ответов, а также определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `POST` | `/api/dashboard/agent/clear-cache` | POST /api/dashboard/agent/clear-cache |
| `POST` | `/api/dashboard/agent/process-kill` | POST /api/dashboard/agent/process-kill |
| `POST` | `/api/dashboard/agent/system-reboot` | POST /api/dashboard/agent/system-reboot |
| `POST` | `/api/dashboard/agent/system-repair` | POST /api/dashboard/agent/system-repair |
| `GET` | `/api/dashboard/docker` | GET /api/dashboard/docker |
| `GET` | `/api/dashboard/docker-containers` | GET /api/dashboard/docker-containers |
| `POST` | `/api/dashboard/docker-containers/delete` | POST /api/dashboard/docker-containers/delete |
| `GET` | `/api/dashboard/docker-images` | GET /api/dashboard/docker-images |
| `POST` | `/api/dashboard/docker-images/delete` | POST /api/dashboard/docker-images/delete |
| `GET` | `/api/dashboard/docker-info` | GET /api/dashboard/docker-info |
| `POST` | `/api/dashboard/docker-prune` | POST /api/dashboard/docker-prune |
| `POST` | `/api/dashboard/drop-caches` | POST /api/dashboard/drop-caches |
| `GET` | `/api/dashboard/host` | GET /api/dashboard/host |
| `POST` | `/api/dashboard/install-docker` | POST /api/dashboard/install-docker |
| `GET` | `/api/dashboard/install-docker-status` | GET /api/dashboard/install-docker-status |
| `GET` | `/api/dashboard/node-context` | GET /api/dashboard/node-context |
| `GET` | `/api/dashboard/nodes` | GET /api/dashboard/nodes |
| `GET` | `/api/dashboard/notifications` | Чтение завершённых событий планировщика и резервного копирования |
| `GET` | `/api/dashboard/snapshot` | GET /api/dashboard/snapshot |
| `GET` | `/api/dashboard/summary` | GET /api/dashboard/summary |
| `GET` | `/api/dashboard/system/updates` | Проверка последнего опубликованного релиза Go-панели |
| `GET` | `/api/dashboard/tasks` | Список активных задач планировщика и планов резервного копирования |

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| Панель управления показывает узел в состоянии offline | Убедитесь, что служба `novus-agent.service` запущена на узле, проверьте TCP `9443`, рассинхронизацию NTP (`±15s`) и откройте раздел **Инфраструктура -> Узлы**. |
| Расхождение версий в репозитории `modules` | В `modules/CHANGELOG.md` указана `1.1.0`, в `CHANGELOG.md` модуля — `1.1.1`, тогда как в `module.json` и `registry/index.json` указана `1.0.0`. |

## 7. Известные ограничения

- Расхождение версий между `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`) и `CHANGELOG.md` модуля (`1.1.1`).
- Устаревший файл маршрутов PHP `src/Backend/Routes/api_system_core.php` содержит нерабочую ссылку на удалённый путь `$projectRoot/app/Modules/SystemCore/Routes/...`.

## 8. Связанные руководства

- `panel-core/docs/user/overview-monitoring-ims.md`
