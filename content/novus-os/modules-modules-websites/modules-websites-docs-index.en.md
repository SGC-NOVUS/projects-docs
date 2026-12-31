---
id: module-websites-index
cluster: novus-os
category: modules-modules-websites
order: 10
status: active
version: 1.2.0
title: Websites, Nginx Virtual Hosts, PHP-FPM & SSL
description: 'Full lifecycle management for classic host-level websites (`/www/sites`)
  and containerized web apps (`/var/lib/novus/volumes/web`, symlinked `/www/containers`):
  24 built-in...'
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/index.md
managed_by: sync_private_docs
---
# Websites, Nginx Virtual Hosts, PHP-FPM & SSL

> **Status:** Active (Go control-plane) · **Module ID:** `websites` · **Disk Version:** `1.2.0` · **Registry Version:** `1.0.0`

Full lifecycle management for classic host-level websites (`/www/sites`) and containerized web apps (`/var/lib/novus/volumes/web`, symlinked `/www/containers`): 24 built-in Nginx presets, v0.8.1-dev Nginx conflict guard, Let's Encrypt HTTP-01 / Cloudflare DNS-01 / custom PEM SSL certificates (auto-renewed every 12h), reverse proxies, redirects, PHP-FPM runtime tuning, Supervisor background apps, basic auth/security hardening, vhost revision history/rollback, and Cloudflare DNS records.

## Key Capabilities

- Create, inspect, configure, switch webroot, keep vhost history/rollback, and delete websites (`/api/websites/*`, 99 paths) and simplified site helpers (`/api/sites/*`, 10 paths).
- Choose from **24 built-in Nginx presets** and configure reverse proxy routes, cache purges, 301/302 redirects, punycode helper, maintenance mode, error pages, and autoindex.
- Provision/upload/renew TLS certificates (Let's Encrypt HTTP-01, Cloudflare DNS-01, or custom PEM) with TLS suite controls.
- Tune PHP-FPM version, extensions, and INI overrides; manage Supervisor background apps; configure Basic Auth, hotlink protection, execute-deny, `open_basedir`, and traffic limits.
- Manage Cloudflare DNS records (`A`, `AAAA`, `CNAME`, `TXT`), proxy status, and verification.

## Documentation Sections

| Document | Audience | Contents |
| --- | --- | --- |
| [Public Summary](public.en.md) | All users | Concise public overview synced to the documentation portal |
| [Architecture](architecture.md) | Engineers / SRE | Go control-plane ownership, agent transport, DB storage, and operational boundaries |
| [User & Operator Manual](manual.md) | Users / Operators / Admins | Permissions, step-by-step workflow, environment variables, and troubleshooting |
| [Technical Specification](technical-spec.md) | Developers / Integrators | Verified manifest metadata, source file inventory, all 109 live routes, and packaging status |
| [OpenAPI 3.1 Slice](openapi.yaml) | Integrators | Machine-readable contract (109 paths, 125 operations extracted from `panel-core`) |

## Related Platform Documentation

- `panel-core/docs/user/infrastructure-workflows.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
- `panel-core/docs/user/end-to-end-journeys.md`
