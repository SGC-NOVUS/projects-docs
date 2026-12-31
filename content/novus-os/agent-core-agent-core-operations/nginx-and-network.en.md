---
id: agent-core-nginx-network
cluster: novus-os
category: agent-core-agent-core-operations
order: 100
status: active
version: 0.8.1-dev
title: Nginx, Presets, Conflict Guard & Network Billing
description: How pkg/nginx manages host websites (24 presets, 4 templates, conflict
  guard for server_name/default_server/limit_req_zone), ACME auto-renewal, and WAN
  traffic billing cycles.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/NGINX_AND_NETWORK.md
managed_by: sync_private_docs
---
# Nginx, Presets, Conflict Guard & Network Billing

`novus-agent` ships dedicated host web-server and network subsystems under `pkg/nginx`, `pkg/acme`, and `internal/modules/network`.

## Nginx Manager (`pkg/nginx`)

- **Presets (`pkg/nginx/presets/*.conf`):** **24** built-in presets covering common PHP, proxy, CMS, and static site layouts.
- **Templates (`pkg/nginx/templates/*.tmpl`):** **4** Go templates for generating virtual hosts and reverse proxies.
- **Error assets (`pkg/nginx/assets/*.html`):** **3** static error page templates.
- **PHP-FPM watchdog:** Monitors and manages PHP-FPM pools invoked via `php_fpm.*` signed intents.

### Conflict Guard (`pkg/nginx/conflicts.go`, added in `v0.8.1-dev`)

Before writing or reloading a virtual host, the conflict guard scans active Nginx site definitions and rejects collisions across:

1. Duplicate **`server_name`** entries sharing the same listening address/port.
2. Duplicate **`default_server`** directives on the same socket.
3. Conflicting **`limit_req_zone`** definitions with the same zone name.

If a save/apply operation returns a conflict error, inspect existing files under `/etc/nginx/sites-enabled/` and `/etc/nginx/conf.d/` for the duplicate directive, remove or rename the conflicting site definition, and re-apply through `novus-panel`.

## Automatic TLS / ACME (`pkg/acme`)

- Runs an auto-renewal loop every **12 hours**.
- Supports Cloudflare DNS-01 challenges via `NOVUS_CLOUDFLARE_API_TOKEN` (fallbacks: `CLOUDFLARE_API_TOKEN`, `CF_API_TOKEN`).
- Stores metadata read by `WebsiteSslCertificates` / `WebsiteSslCertificate` and `ssl.*` intents under `NOVUS_AGENT_SSL_CERT_DIR` (default `/etc/novus/certs`).

## WAN Traffic Collector & Billing Cycles (`internal/modules/network`)

- **`traffic_collector`**, **`wan_detector`**, and **`wan_history`** sample host network interfaces and persist per-cycle usage deltas.
- Exposed over signed gRPC via `GetNetworkUsageReport`, `InitializeNetworkCycle`, `ReconfigureNetworkCycle`, and `GetWanTrafficDeltas`.
- Use `novus-grpc-probe -mode network-usage` or `-mode wan-deltas` to verify live counters from the command line.
