---
id: user-overview-monitoring-ims
cluster: novus-os
category: panel-core-panel-core-manual
order: 40
status: active
version: 0.12.1-dev
title: Огляд, моніторинг та IMS
description: "Детальний поекранний посібник щодо дашборду (/), моніторингу (/monitoring) з усіма 6 модальними вікнами та обмеженнями валідації, публічних сторінок статусу й віджетів, циклів WAN-трафіку та IMS / Service Desk (/service-desk)."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/overview-monitoring-ims.md
managed_by: sync_private_docs
---
# Огляд, моніторинг та IMS

Охоплює групу бічного меню **Огляд**: **Дашборд (`/`)**, **IMS / Service Desk (`/service-desk`)** та **Моніторинг (`/monitoring`)**.

---

## 1. Дашборд (`/`, `OverviewIndex.vue`)

**Базовий API:** `GET /api/dashboard/snapshot` (та верхня панель `GET /api/dashboard/notifications?limit=20`).

- **Верхня сітка KPI (4 колонки):** підсумовує показники вибраного вузла (`sgc.selected_node`): CPU, RAM, використання диска (вимірюється за `NOVUS_AGENT_TELEMETRY_DISK_MOUNT`, типово `/`), аптайм, запущені та зупинені контейнери, розміщені вебсайти й стан агента.
- **Налаштовувані розділи огляду:** використовуйте прапорці видимості (`overviewItems()`), щоб показувати або приховувати розділи відповідно до свого робочого процесу.
- **Швидка дія квоти мережі:** відкриває глобальне вікно `NodeNetworkQuotaModal.vue` (`novus:open-network-quota`) безпосередньо з дашборду.
- **Рушій живих віджетів:** прив'язки DOM у реальному часі всередині `DashboardPanelContent.html` використовують легковагий Alpine.js усередині оболонки Vue 3.
- **Швидке відновлення:** якщо вузол відображається як офлайн, перейдіть до **Інфраструктура → Вузли**, щоб перевірити доступність, розбіжність NTP (`±15s`) і стан служби `novus-agent`.

---

## 2. Моніторинг (`/monitoring`, `MonitoringIndex.vue`)

Планується завданням `monitor_tick` на `novus-panel` і виконується на сполучених вузлах `novus-agent` через `panel_command_worker` (`monitoring.probe.execute`) або підписані ендпоінти HTTP-перевірок.

### Розділи робочої області та фільтри
- **`targets`** — фільтрація за **`search`**, **`kind`** та **`status`**.
- **`status_pages`** — конструктор публічних сторінок статусу та стрічка опублікованих інцидентів.

### Підтримувані типи перевірок (probe kinds)

| Тип | Що перевіряє | Параметри протоколу |
| --- | --- | --- |
| **`http`** | Доступність HTTP/HTTPS та перевірки тверджень | `http_method`, `http_headers`, `http_body`, `http_follow_redirects`, `http_verify_tls`, `http_body_contains`, `http_body_regex`, `expect_status` (`2xx`, `200,204`) |
| **`tcp`** | Доступність TCP-порту | `tcp_tls`, `tcp_expect_banner`, `tcp_read_bytes` |
| **`ping`** | Затримка ICMP echo та втрата пакетів | `ping_count` (потрібен бінарник `ping` та права ICMP на вузлі) |
| **`dns`** | Розв'язання DNS-записів | `dns_expect_type`, `dns_expect_value` |
| **`a2s`** | Запит до ігрового сервера Source | `a2s_payload` (`info`, `player`, `rules`) |

> **Примітка щодо непідтримуваного типу:** `docker` **не** є підтримуваним типом перевірки в `panel_command_worker`; його використання повертає **`unsupported_kind`**.

### Усі 6 модальних вікон моніторингу та точні діапазони валідації

| ID вікна | Призначення | Поля та обмеження валідації |
| --- | --- | --- |
| **`monitoring-new-target`** / **`monitoring-edit-target`** | Створення або редагування цілі перевірки | `name`, `kind`, `target`, `impact_level`, `expect_status`, `tags`, `is_enabled`, `notify`, **`interval_sec`** (`15..3600`), **`timeout_ms`** (`500..30000`), **`failure_threshold`** (`1..20`), **`recovery_threshold`** (`1..20`) |
| **`monitoring-workspace-settings`** | Опитування інтерфейсу та щільність графіків | `auto_refresh_enabled`, **`refresh_interval_sec`** (`15..300`), **`heartbeat_points`** (`12..80`) |
| **`monitoring-history`** | Історія запусків перевірок і ряди затримок | Графік лише для читання + журнал сирих подій |
| **`monitoring-status-page-builder`** | Налаштування публічної сторінки статусу | `brand_name`, `custom_domain`, `headline`, `is_public`, `refresh_interval_sec`, `analytics_type`, `analytics_value`, `analytics_script_url` |
| **`monitoring-incident-publish`** | Публікація інциденту на сторінці статусу | `page_id`, `title`, `status`, `body`, `ai_summary` *(необов'язковий AI-звіт)*, `is_published` |

### Ендпоінти та віджети публічної сторінки статусу
Щойно сторінка статусу позначена як **`is_public = true`**, неавтентифіковані відвідувачі отримують доступ до:
- `GET /api/v1/public/monitoring/{page_uuid}`
- `GET /api/v1/public/monitoring/{page_uuid}/widget/summary`
- `GET /api/v1/public/monitoring/{page_uuid}/widget/badge.svg`
- `GET /api/v1/public/monitoring/{page_uuid}/widget/frame`
- `GET /api/v1/public/monitoring/{page_uuid}/widget.js`

### API-ендпоінти моніторингу
`/api/dashboard/nodes`, `/api/monitoring/targets`, `/targets/create`, `/targets/update`, `/targets/delete`, `/probe` *(негайний тестовий запуск)*, `/tick` *(ручний тік планувальника)*, `/history`, `/telemetry/series`, `/status-pages`, `/status-pages/save`, `/status-pages/incidents/publish`, `/status-pages/incidents/ai-report`.

### WAN-трафік і білінгові цикли
Коли `NOVUS_NETWORK_CYCLE_AGENT_IDS` містить перелік цільових UUIDv7 агентів на `novus-panel`, умовний воркер `runNetworkCycles` збирає періодичні дельти інтерфейсів із `novus-agent` (`GetNetworkUsageReport`, `GetWanTrafficDeltas`) для розрахунку щомісячного споживання смуги та сповіщень про квоти.

---

## 3. IMS / Service Desk (`/service-desk`, `ImsIndex.vue`)

Обслуговується **`core-go/internal/domains/ims`** та ізольованою базою даних **`novus_sd`** PostgreSQL 18 (`0013_novus_sd_setup_surfaces_pg18.sql`).

### Поля модального вікна інциденту (`ims-incident-modal`)
- `title` — короткий заголовок
- `external_id` — необов'язкове посилання на тікет/трекер
- `type` — категорія інциденту
- `status` — статус життєвого циклу
- `impact_level` — рівень критичності
- `description` — детальний опис і нотатки оператора
- `start_at` / `end_at` — формат **`YYYY-MM-DD HH:mm:ss`**
- `notify` — прапорець запуску вихідного сповіщення (наприклад, у Telegram за наявності налаштування)
- Поле пошуку: `filters.search`

### Базові API
- `GET /api/ims/stats`
- `GET /api/ims/incidents`, `GET /api/ims/incidents/get`
- `POST /api/ims/incidents/validate`, `GET /api/ims/sla/preview`
- `POST /api/ims/incidents/create`, `/update`, `/close`, `/delete`
- `POST /api/ims/telegram/test`
- `POST /api/ims/service-desk/archive` *(переносить застарілі закриті `sd_tickets`/`sd_ticket_messages` до `sd_archive_*`, також викликається автоматично воркером `sd_archiver`, яким керує `NOVUS_SD_ARCHIVE_MONTHS`)*

> **Уточнення щодо зовнішнього `modules/service-desk`:** автономний каталог плагіна `SGC-NOVUS/modules/modules/service-desk` наразі є **заглушкою** (0 файлів фронтенду, 0 контролерів, 0 маршрутів). Завжди використовуйте вбудований екран панелі `/service-desk`, що обслуговується Go-доменом `ims`.
