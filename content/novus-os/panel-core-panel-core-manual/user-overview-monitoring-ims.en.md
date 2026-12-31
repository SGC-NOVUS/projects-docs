---
id: user-overview-monitoring-ims
cluster: novus-os
category: panel-core-panel-core-manual
order: 40
status: active
version: 0.12.1-dev
title: Overview, Monitoring & IMS
description: Detailed screen-by-screen guide to Dashboard (/), Monitoring (/monitoring)
  with all 6 modals and validation limits, public status pages and widgets, WAN traffic
  cycles, and IMS / Service Desk (/service-desk).
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/overview-monitoring-ims.md
managed_by: sync_private_docs
---
# Overview, Monitoring & IMS

Covers the **Overview** sidebar group: **Dashboard (`/`)**, **IMS / Service Desk (`/service-desk`)**, and **Monitoring (`/monitoring`)**.

---

## 1. Dashboard (`/`, `OverviewIndex.vue`)

**Backing API:** `GET /api/dashboard/snapshot` (plus topbar `GET /api/dashboard/notifications?limit=20`).

- **Top KPI Grid (4 columns):** Summarizes the currently selected node (`sgc.selected_node`): CPU, RAM, disk usage (sampled from `NOVUS_AGENT_TELEMETRY_DISK_MOUNT`, default `/`), uptime, running vs stopped containers, hosted websites, and agent health.
- **Customizable Overview Sections:** Use the visibility checkboxes (`overviewItems()`) to show/hide sections matching your workflow.
- **Network Quota Quick Action:** Opens the global `NodeNetworkQuotaModal.vue` (`novus:open-network-quota`) directly from the dashboard.
- **Live Widget Engine:** Real-time DOM bindings inside `DashboardPanelContent.html` use lightweight Alpine.js inside the Vue 3 shell.
- **Quick Recovery:** If a node appears offline, click **Infrastructure → Nodes** to inspect reachability, NTP skew (`±15s`), and `novus-agent` service status.

---

## 2. Monitoring (`/monitoring`, `MonitoringIndex.vue`)

Scheduled by `monitor_tick` on `novus-panel` and executed on paired `novus-agent` nodes via `panel_command_worker` (`monitoring.probe.execute`) or signed HTTP probe endpoints.

### Workspace Sections & Filters
- **`targets`** — Filter by **`search`**, **`kind`**, and **`status`**.
- **`status_pages`** — Public status page builder and published incident feed.

### Supported Probe Kinds

| Kind | What It Checks | Protocol-Specific Options |
| --- | --- | --- |
| **`http`** | HTTP/HTTPS availability & assertions | `http_method`, `http_headers`, `http_body`, `http_follow_redirects`, `http_verify_tls`, `http_body_contains`, `http_body_regex`, `expect_status` (`2xx`, `200,204`) |
| **`tcp`** | TCP port reachability | `tcp_tls`, `tcp_expect_banner`, `tcp_read_bytes` |
| **`ping`** | ICMP echo latency & packet loss | `ping_count` (requires `ping` binary and ICMP rights on node) |
| **`dns`** | DNS record resolution | `dns_expect_type`, `dns_expect_value` |
| **`a2s`** | Source game server query | `a2s_payload` (`info`, `player`, `rules`) |

> **Unsupported kind note:** `docker` is **not** a supported probe kind in `panel_command_worker`; using it returns **`unsupported_kind`**.

### All 6 Monitoring Modals & Exact Validation Ranges

| Modal ID | Purpose | Fields & Validation Constraints |
| --- | --- | --- |
| **`monitoring-new-target`** / **`monitoring-edit-target`** | Create or edit a probe target | `name`, `kind`, `target`, `impact_level`, `expect_status`, `tags`, `is_enabled`, `notify`, **`interval_sec`** (`15..3600`), **`timeout_ms`** (`500..30000`), **`failure_threshold`** (`1..20`), **`recovery_threshold`** (`1..20`) |
| **`monitoring-workspace-settings`** | UI polling & chart density | `auto_refresh_enabled`, **`refresh_interval_sec`** (`15..300`), **`heartbeat_points`** (`12..80`) |
| **`monitoring-history`** | Probe run history & latency series | Read-only chart + raw event log |
| **`monitoring-status-page-builder`** | Public status page settings | `brand_name`, `custom_domain`, `headline`, `is_public`, `refresh_interval_sec`, `analytics_type`, `analytics_value`, `analytics_script_url` |
| **`monitoring-incident-publish`** | Publish incident to a status page | `page_id`, `title`, `status`, `body`, `ai_summary` *(optional AI report)*, `is_published` |

### Public Status Page Endpoints & Embeds
Once a status page is marked **`is_public = true`**, unauthenticated viewers can access:
- `GET /api/v1/public/monitoring/{page_uuid}`
- `GET /api/v1/public/monitoring/{page_uuid}/widget/summary`
- `GET /api/v1/public/monitoring/{page_uuid}/widget/badge.svg`
- `GET /api/v1/public/monitoring/{page_uuid}/widget/frame`
- `GET /api/v1/public/monitoring/{page_uuid}/widget.js`

### Monitoring API Endpoints
`/api/dashboard/nodes`, `/api/monitoring/targets`, `/targets/create`, `/targets/update`, `/targets/delete`, `/probe` *(immediate test run)*, `/tick` *(manual scheduler tick)*, `/history`, `/telemetry/series`, `/status-pages`, `/status-pages/save`, `/status-pages/incidents/publish`, `/status-pages/incidents/ai-report`.

### WAN Traffic & Billing Cycles
When `NOVUS_NETWORK_CYCLE_AGENT_IDS` lists target agent UUIDv7s on `novus-panel`, the conditional `runNetworkCycles` worker collects periodic interface deltas from `novus-agent` (`GetNetworkUsageReport`, `GetWanTrafficDeltas`) to compute monthly bandwidth usage and quota alerts.

---

## 3. IMS / Service Desk (`/service-desk`, `ImsIndex.vue`)

Backed by **`core-go/internal/domains/ims`** and the isolated **`novus_sd`** PostgreSQL 18 database (`0013_novus_sd_setup_surfaces_pg18.sql`).

### Incident Modal (`ims-incident-modal`) Fields
- `title` — short headline
- `external_id` — optional ticket/tracking reference
- `type` — incident category
- `status` — lifecycle status
- `impact_level` — severity level
- `description` — detailed summary and operator notes
- `start_at` / `end_at` — format **`YYYY-MM-DD HH:mm:ss`**
- `notify` — checkbox triggering outbound notification (e.g., Telegram when configured)
- Search input: `filters.search`

### Backing APIs
- `GET /api/ims/stats`
- `GET /api/ims/incidents`, `GET /api/ims/incidents/get`
- `POST /api/ims/incidents/validate`, `GET /api/ims/sla/preview`
- `POST /api/ims/incidents/create`, `/update`, `/close`, `/delete`
- `POST /api/ims/telegram/test`
- `POST /api/ims/service-desk/archive` *(moves aged closed `sd_tickets`/`sd_ticket_messages` into `sd_archive_*`, also invoked automatically by the `sd_archiver` worker controlled by `NOVUS_SD_ARCHIVE_MONTHS`)*

> **External `modules/service-desk` clarification:** The standalone plugin directory `SGC-NOVUS/modules/modules/service-desk` is currently a **stub** (0 frontend files, 0 controllers, 0 routes). Always use the built-in Panel `/service-desk` screen backed by the Go `ims` domain.
