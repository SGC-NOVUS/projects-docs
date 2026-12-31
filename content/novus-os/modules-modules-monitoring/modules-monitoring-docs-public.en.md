---
id: module-monitoring-public
cluster: novus-os
category: modules-modules-monitoring
order: 20
status: active
version: 1.0.0
title: Monitoring, Probes & Public Status Pages — Public Summary
description: Schedules multi-protocol health probes (`http`, `tcp`, `ping`, `dns`,
  `a2s`) executed by paired `novus-agent` nodes, tracks probe history and telemetry
  series, serves publi...
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/monitoring/docs/public.en.md
managed_by: sync_private_docs
---
# Monitoring, Probes & Public Status Pages

- **Module ID:** `monitoring`
- **Status:** Active (Go control-plane)
- **Version:** `1.0.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 21 paths (21 operations)

## Summary

Schedules multi-protocol health probes (`http`, `tcp`, `ping`, `dns`, `a2s`) executed by paired `novus-agent` nodes, tracks probe history and telemetry series, serves public status pages and embeddable SVG/JS/iframe widgets, and coordinates optional WAN traffic billing cycles.

## Capabilities

- CRUD monitoring targets (`/api/monitoring/targets*`), run ad-hoc probes (`/probe`), force scheduler ticks (`/tick`), and inspect history/telemetry series (`/history`, `/telemetry/series`).
- Manage public status pages (`/public-page/default`, `/status-pages`, `/status-pages/save`), publish status incidents (`/status-pages/incidents/publish`), and trigger AI incident summaries (`/status-pages/incidents/ai-report`).
- Serve public widgets (`/api/v1/public/monitoring/{page_uuid}`: summary, `badge.svg`, `frame`, `widget.js`).
- Serve cached game map thumbnails (`/api/maps/thumb/{map}`, `/cache/map_thumbs/{map}`).

## Current Limitations & Caveats

- `registry/index.json` has a stale `slots.sidebar.order: 2` collision with `ims` (on disk `ims` is `1` and `monitoring` is `2`).
- InfluxDB references in legacy PHP `InfluxTelemetryService.php` are obsolete — active Go monitoring stores data in PostgreSQL 18.

## Permissions

- `platform.monitoring.read`
