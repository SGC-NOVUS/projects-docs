---
id: module-websites-public
cluster: novus-os
category: modules-modules-websites
order: 20
status: active
version: 1.2.0
title: Websites, Nginx Virtual Hosts, PHP-FPM & SSL — Public Summary
description: 'Full lifecycle management for classic host-level websites (`/www/sites`)
  and containerized web apps (`/var/lib/novus/volumes/web`, symlinked `/www/containers`):
  24 built-in...'
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/public.en.md
managed_by: sync_private_docs
---
# Websites, Nginx Virtual Hosts, PHP-FPM & SSL

- **Module ID:** `websites`
- **Status:** Active (Go control-plane)
- **Version:** `1.2.0` (registry: `1.0.0`)
- **Runtime Mode:** `plugin`
- **Platform Contract:** `panel-agent-api@1.0.0`
- **Active OpenAPI 3.1 Paths:** 109 paths (125 operations)

## Summary

Full lifecycle management for classic host-level websites (`/www/sites`) and containerized web apps (`/var/lib/novus/volumes/web`, symlinked `/www/containers`): 24 built-in Nginx presets, v0.8.1-dev Nginx conflict guard, Let's Encrypt HTTP-01 / Cloudflare DNS-01 / custom PEM SSL certificates (auto-renewed every 12h), reverse proxies, redirects, PHP-FPM runtime tuning, Supervisor background apps, basic auth/security hardening, vhost revision history/rollback, and Cloudflare DNS records.

## Capabilities

- Create, inspect, configure, switch webroot, keep vhost history/rollback, and delete websites (`/api/websites/*`, 99 paths) and simplified site helpers (`/api/sites/*`, 10 paths).
- Choose from **24 built-in Nginx presets** and configure reverse proxy routes, cache purges, 301/302 redirects, punycode helper, maintenance mode, error pages, and autoindex.
- Provision/upload/renew TLS certificates (Let's Encrypt HTTP-01, Cloudflare DNS-01, or custom PEM) with TLS suite controls.
- Tune PHP-FPM version, extensions, and INI overrides; manage Supervisor background apps; configure Basic Auth, hotlink protection, execute-deny, `open_basedir`, and traffic limits.
- Manage Cloudflare DNS records (`A`, `AAAA`, `CNAME`, `TXT`), proxy status, and verification.

## Current Limitations & Caveats

- Version/registry mismatch: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, stale `install_requirements: ["nginx", "certbot", "php-fpm"]` vs `["nginx", "php-fpm"]` on disk), `modules/CHANGELOG.md` (`1.4.0`).
- `releases/websites/1.2.0/` exists; verify signature status before strict signed installs.

## Permissions

- `platform.websites.read`
- `platform.websites.manage`
