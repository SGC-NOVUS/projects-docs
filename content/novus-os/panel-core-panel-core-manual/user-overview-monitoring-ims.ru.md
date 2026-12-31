---
id: user-overview-monitoring-ims
cluster: novus-os
category: panel-core-panel-core-manual
order: 40
status: active
version: 0.12.1-dev
title: Обзор, мониторинг и IMS
description: "Подробное поэкранное руководство по дашборду (/), мониторингу (/monitoring) со всеми 6 модальными окнами и ограничениями валидации, публичным страницам статуса и виджетам, циклам WAN-трафика и IMS / Service Desk (/service-desk)."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/overview-monitoring-ims.md
managed_by: sync_private_docs
---
# Обзор, мониторинг и IMS

Охватывает группу бокового меню **Обзор**: **Дашборд (`/`)**, **IMS / Service Desk (`/service-desk`)** и **Мониторинг (`/monitoring`)**.

---

## 1. Дашборд (`/`, `OverviewIndex.vue`)

**Обслуживающий API:** `GET /api/dashboard/snapshot` (плюс верхняя панель `GET /api/dashboard/notifications?limit=20`).

- **Верхняя сетка KPI (4 колонки):** суммирует показатели выбранного узла (`sgc.selected_node`): CPU, RAM, использование диска (измеряется по `NOVUS_AGENT_TELEMETRY_DISK_MOUNT`, по умолчанию `/`), аптайм, запущенные и остановленные контейнеры, размещенные веб-сайты и состояние агента.
- **Настраиваемые разделы обзора:** используйте флажки видимости (`overviewItems()`) для отображения или скрытия разделов под свой рабочий процесс.
- **Быстрое действие квоты сети:** открывает глобальное окно `NodeNetworkQuotaModal.vue` (`novus:open-network-quota`) прямо с дашборда.
- **Движок живых виджетов:** привязки DOM в реальном времени внутри `DashboardPanelContent.html` используют легковесный Alpine.js внутри оболочки Vue 3.
- **Быстрое восстановление:** если узел отображается как офлайн, откройте **Инфраструктура → Узлы**, чтобы проверить доступность, расхождение NTP (`±15s`) и статус службы `novus-agent`.

---

## 2. Мониторинг (`/monitoring`, `MonitoringIndex.vue`)

Планируется задачей `monitor_tick` на `novus-panel` и выполняется на сопряженных узлах `novus-agent` через `panel_command_worker` (`monitoring.probe.execute`) или подписанные эндпоинты HTTP-проверок.

### Разделы рабочей области и фильтры
- **`targets`** — фильтрация по **`search`**, **`kind`** и **`status`**.
- **`status_pages`** — конструктор публичных страниц статуса и лента опубликованных инцидентов.

### Поддерживаемые типы проверок (probe kinds)

| Тип | Что проверяет | Параметры протокола |
| --- | --- | --- |
| **`http`** | Доступность HTTP/HTTPS и проверки утверждений | `http_method`, `http_headers`, `http_body`, `http_follow_redirects`, `http_verify_tls`, `http_body_contains`, `http_body_regex`, `expect_status` (`2xx`, `200,204`) |
| **`tcp`** | Доступность TCP-порта | `tcp_tls`, `tcp_expect_banner`, `tcp_read_bytes` |
| **`ping`** | Задержка ICMP echo и потеря пакетов | `ping_count` (требуется бинарник `ping` и права ICMP на узле) |
| **`dns`** | Разрешение DNS-записей | `dns_expect_type`, `dns_expect_value` |
| **`a2s`** | Запрос к игровому серверу Source | `a2s_payload` (`info`, `player`, `rules`) |

> **Примечание о неподдерживаемом типе:** `docker` **не** является поддерживаемым типом проверки в `panel_command_worker`; его использование возвращает **`unsupported_kind`**.

### Все 6 модальных окон мониторинга и точные диапазоны валидации

| ID окна | Назначение | Поля и ограничения валидации |
| --- | --- | --- |
| **`monitoring-new-target`** / **`monitoring-edit-target`** | Создание или редактирование цели проверки | `name`, `kind`, `target`, `impact_level`, `expect_status`, `tags`, `is_enabled`, `notify`, **`interval_sec`** (`15..3600`), **`timeout_ms`** (`500..30000`), **`failure_threshold`** (`1..20`), **`recovery_threshold`** (`1..20`) |
| **`monitoring-workspace-settings`** | Опрос интерфейса и плотность графиков | `auto_refresh_enabled`, **`refresh_interval_sec`** (`15..300`), **`heartbeat_points`** (`12..80`) |
| **`monitoring-history`** | История запусков проверок и ряды задержек | График только для чтения + журнал сырых событий |
| **`monitoring-status-page-builder`** | Настройки публичной страницы статуса | `brand_name`, `custom_domain`, `headline`, `is_public`, `refresh_interval_sec`, `analytics_type`, `analytics_value`, `analytics_script_url` |
| **`monitoring-incident-publish`** | Публикация инцидента на странице статуса | `page_id`, `title`, `status`, `body`, `ai_summary` *(необязательный AI-отчет)*, `is_published` |

### Эндпоинты и виджеты публичной страницы статуса
Как только страница статуса помечена как **`is_public = true`**, неаутентифицированные посетители получают доступ к:
- `GET /api/v1/public/monitoring/{page_uuid}`
- `GET /api/v1/public/monitoring/{page_uuid}/widget/summary`
- `GET /api/v1/public/monitoring/{page_uuid}/widget/badge.svg`
- `GET /api/v1/public/monitoring/{page_uuid}/widget/frame`
- `GET /api/v1/public/monitoring/{page_uuid}/widget.js`

### API-эндпоинты мониторинга
`/api/dashboard/nodes`, `/api/monitoring/targets`, `/targets/create`, `/targets/update`, `/targets/delete`, `/probe` *(немедленный тестовый запуск)*, `/tick` *(ручной тик планировщика)*, `/history`, `/telemetry/series`, `/status-pages`, `/status-pages/save`, `/status-pages/incidents/publish`, `/status-pages/incidents/ai-report`.

### WAN-трафик и биллинговые циклы
Когда `NOVUS_NETWORK_CYCLE_AGENT_IDS` перечисляет целевые UUIDv7 агентов на `novus-panel`, условный воркер `runNetworkCycles` собирает периодические дельты интерфейсов с `novus-agent` (`GetNetworkUsageReport`, `GetWanTrafficDeltas`) для расчета ежемесячного потребления полосы и оповещений о квотах.

---

## 3. IMS / Service Desk (`/service-desk`, `ImsIndex.vue`)

Обслуживается **`core-go/internal/domains/ims`** и изолированной базой данных **`novus_sd`** PostgreSQL 18 (`0013_novus_sd_setup_surfaces_pg18.sql`).

### Поля модального окна инцидента (`ims-incident-modal`)
- `title` — краткий заголовок
- `external_id` — необязательная ссылка на тикет/трекер
- `type` — категория инцидента
- `status` — статус жизненного цикла
- `impact_level` — уровень критичности
- `description` — подробное описание и заметки оператора
- `start_at` / `end_at` — формат **`YYYY-MM-DD HH:mm:ss`**
- `notify` — флажок запуска исходящего уведомления (например, в Telegram при наличии настройки)
- Поле поиска: `filters.search`

### Обслуживающие API
- `GET /api/ims/stats`
- `GET /api/ims/incidents`, `GET /api/ims/incidents/get`
- `POST /api/ims/incidents/validate`, `GET /api/ims/sla/preview`
- `POST /api/ims/incidents/create`, `/update`, `/close`, `/delete`
- `POST /api/ims/telegram/test`
- `POST /api/ims/service-desk/archive` *(переносит устаревшие закрытые `sd_tickets`/`sd_ticket_messages` в `sd_archive_*`, также вызывается автоматически воркером `sd_archiver`, управляемым `NOVUS_SD_ARCHIVE_MONTHS`)*

> **Уточнение по внешнему `modules/service-desk`:** автономный каталог плагина `SGC-NOVUS/modules/modules/service-desk` в настоящее время является **заглушкой** (0 файлов фронтенда, 0 контроллеров, 0 маршрутов). Всегда используйте встроенный экран панели `/service-desk`, обслуживаемый Go-доменом `ims`.
