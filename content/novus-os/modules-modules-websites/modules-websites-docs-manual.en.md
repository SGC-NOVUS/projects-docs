---
id: module-websites-manual
cluster: novus-os
category: modules-modules-websites
order: 40
status: active
version: 1.2.0
title: Websites, Nginx Virtual Hosts, PHP-FPM & SSL — User & Operator Manual
description: Permissions, step-by-step operational workflows, configuration variables,
  and troubleshooting for module websites.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/manual.md
managed_by: sync_private_docs
---
# Websites, Nginx Virtual Hosts, PHP-FPM & SSL — User & Operator Manual

> **Status:** Active (Go control-plane) · **Module ID:** `websites` · **Version:** `1.2.0`

## 1. Overview

Full lifecycle management for classic host-level websites (`/www/sites`) and containerized web apps (`/var/lib/novus/volumes/web`, symlinked `/www/containers`): 24 built-in Nginx presets, v0.8.1-dev Nginx conflict guard, Let's Encrypt HTTP-01 / Cloudflare DNS-01 / custom PEM SSL certificates (auto-renewed every 12h), reverse proxies, redirects, PHP-FPM runtime tuning, Supervisor background apps, basic auth/security hardening, vhost revision history/rollback, and Cloudflare DNS records.

## 2. Required Permissions & Role Mapping

### Active Go Runtime Permissions (`panel-core` Migrations `0014`, `0029`, `0042`)

- `platform.site.manage` (`admin`, `global_admin`, `system_admin`, `server_admin`, `operator`)

> **Role seeding note:** In `0014_novus_id_iam_vfs_baseline_pg18.sql`, the `db_manager` role inherits `viewer` and receives **no direct extra grants** until an administrator assigns `platform.database.*` permissions explicitly.

### Legacy `module.json` Declared Strings

- `platform.websites.read`
- `platform.websites.manage`

Sensitive mutations may return HTTP **`423 step_up_required`**, prompting a fresh TOTP MFA verification before retrying.

## 3. Step-by-Step Operational Workflow

1. **Create DNS first:** Point `site.domain.com` (and optional `www.site.domain.com`) to the target node IP.
2. **Add website:** Open **Infrastructure -> Websites -> Add Website**, enter primary domain, aliases, runtime (static / PHP / proxy / container target), and Nginx preset.
3. **Enable SSL:** Open the **SSL** tab and issue Let's Encrypt HTTP-01 (requires TCP `80` reachable), Cloudflare DNS-01 (requires API token), or paste custom PEM cert/key.
4. **Harden & tune:** Enable HTTP Basic Auth, execute-deny on upload dirs, `open_basedir`, and appropriate PHP-FPM/INI limits.
5. **Verify & roll back if needed:** Check `https://site.domain.com` and configure an HTTP monitoring probe. Use the **History** tab to revert any broken vhost change.

## 4. Environment & Runtime Controls

- `CLOUDFLARE_API_TOKEN`
- `NOVUS_WEBSITE_PHP_VERSION`
- `NOVUS_WEBSITE_PHP_EXTENSIONS`
- `NOVUS_PHP_INI_MEMORY_LIMIT`
- `NOVUS_PHP_INI_UPLOAD_MAX_FILESIZE`
- `NOVUS_PHP_INI_MAX_EXECUTION_TIME`

## 5. Active Control-Plane Endpoints (109 Paths)

For full request/response schemas and component definitions, see [openapi.yaml](openapi.yaml).

| Method(s) | Path | Summary |
| --- | --- | --- |
| `POST` | `/api/sites/destroy` | POST /api/sites/destroy |
| `POST` | `/api/sites/dns/config` | POST /api/sites/dns/config |
| `POST` | `/api/sites/dns/delete` | POST /api/sites/dns/delete |
| `GET` | `/api/sites/dns/list` | GET /api/sites/dns/list |
| `POST` | `/api/sites/dns/proxy` | POST /api/sites/dns/proxy |
| `GET` | `/api/sites/dns/status` | GET /api/sites/dns/status |
| `POST` | `/api/sites/dns/upsert` | POST /api/sites/dns/upsert |
| `POST` | `/api/sites/ports/close` | POST /api/sites/ports/close |
| `POST` | `/api/sites/ports/open` | POST /api/sites/ports/open |
| `POST` | `/api/sites/provision` | POST /api/sites/provision |
| `GET` | `/api/websites/autoindex/get` | GET /api/websites/autoindex/get |
| `POST` | `/api/websites/autoindex/set` | POST /api/websites/autoindex/set |
| `GET` | `/api/websites/backups` | GET /api/websites/backups |
| `POST` | `/api/websites/backups/create` | POST /api/websites/backups/create |
| `POST` | `/api/websites/backups/delete` | POST /api/websites/backups/delete |
| `GET` | `/api/websites/backups/download` | GET /api/websites/backups/download |
| `POST` | `/api/websites/backups/restore` | POST /api/websites/backups/restore |
| `GET`, `POST` | `/api/websites/default-index` | GET /api/websites/default-index |
| `GET` | `/api/websites/default-site/get` | GET /api/websites/default-site/get |
| `POST` | `/api/websites/default-site/set` | POST /api/websites/default-site/set |
| `GET` | `/api/websites/directories/scan` | GET /api/websites/directories/scan |
| `GET` | `/api/websites/error-pages/get` | GET /api/websites/error-pages/get |
| `POST` | `/api/websites/error-pages/set` | POST /api/websites/error-pages/set |
| `POST` | `/api/websites/execute-deny/delete` | POST /api/websites/execute-deny/delete |
| `GET` | `/api/websites/execute-deny/list` | GET /api/websites/execute-deny/list |
| `POST` | `/api/websites/execute-deny/save` | POST /api/websites/execute-deny/save |
| `GET`, `POST` | `/api/websites/global/cdn-realip` | GET /api/websites/global/cdn-realip |
| `GET`, `POST` | `/api/websites/global/php-cli` | GET /api/websites/global/php-cli |
| `GET`, `POST` | `/api/websites/global/rules` | GET /api/websites/global/rules |
| `GET`, `POST` | `/api/websites/global/welcome-page` | GET /api/websites/global/welcome-page |
| `GET`, `POST` | `/api/websites/hotlink` | GET /api/websites/hotlink |
| `GET`, `POST` | `/api/websites/index` | GET /api/websites/index |
| `POST` | `/api/websites/matrix/deploy` | POST /api/websites/matrix/deploy |
| `GET` | `/api/websites/matrix/templates` | GET /api/websites/matrix/templates |
| `POST` | `/api/websites/nginx/reload` | POST /api/websites/nginx/reload |
| `GET` | `/api/websites/nginx/test` | GET /api/websites/nginx/test |
| `GET`, `POST` | `/api/websites/open-basedir` | GET /api/websites/open-basedir |
| `GET` | `/api/websites/php` | GET /api/websites/php |
| `GET`, `POST` | `/api/websites/php/ini` | GET /api/websites/php/ini |
| `POST` | `/api/websites/php/reload` | POST /api/websites/php/reload |
| `POST` | `/api/websites/php/restart` | POST /api/websites/php/restart |
| `POST` | `/api/websites/proxy/cache/purge` | POST /api/websites/proxy/cache/purge |
| `POST` | `/api/websites/proxy/delete` | POST /api/websites/proxy/delete |
| `POST` | `/api/websites/proxy/purge-cache` | POST /api/websites/proxy/purge-cache |
| `GET` | `/api/websites/proxy/routes` | GET /api/websites/proxy/routes |
| `POST` | `/api/websites/proxy/routes/delete` | POST /api/websites/proxy/routes/delete |
| `POST` | `/api/websites/proxy/routes/save` | POST /api/websites/proxy/routes/save |
| `POST` | `/api/websites/proxy/save` | POST /api/websites/proxy/save |
| `GET` | `/api/websites/punycode/convert` | GET /api/websites/punycode/convert |
| `GET` | `/api/websites/redirects` | GET /api/websites/redirects |
| `POST` | `/api/websites/redirects/delete` | POST /api/websites/redirects/delete |
| `POST` | `/api/websites/redirects/save` | POST /api/websites/redirects/save |
| `POST` | `/api/websites/redirects/toggle` | POST /api/websites/redirects/toggle |
| `GET` | `/api/websites/rewrite` | GET /api/websites/rewrite |
| `POST` | `/api/websites/rewrite/preset` | POST /api/websites/rewrite/preset |
| `GET` | `/api/websites/rewrite/presets` | GET /api/websites/rewrite/presets |
| `POST` | `/api/websites/rewrite/save` | POST /api/websites/rewrite/save |
| `GET` | `/api/websites/security/auth` | GET /api/websites/security/auth |
| `POST` | `/api/websites/security/auth/remove` | POST /api/websites/security/auth/remove |
| `POST` | `/api/websites/security/auth/set` | POST /api/websites/security/auth/set |
| `GET`, `POST` | `/api/websites/security/hotlink` | GET /api/websites/security/hotlink |
| `GET`, `POST` | `/api/websites/security/traffic-limit` | GET /api/websites/security/traffic-limit |
| `GET` | `/api/websites/site` | GET /api/websites/site |
| `POST` | `/api/websites/site/adopt` | POST /api/websites/site/adopt |
| `POST` | `/api/websites/site/aliases` | Update website domain aliases on a specific node |
| `POST` | `/api/websites/site/clear-cache` | POST /api/websites/site/clear-cache |
| `POST` | `/api/websites/site/clone` | POST /api/websites/site/clone |
| `POST` | `/api/websites/site/config/raw` | Apply raw website configuration on a specific node |
| `POST` | `/api/websites/site/create` | POST /api/websites/site/create |
| `POST` | `/api/websites/site/delete` | POST /api/websites/site/delete |
| `POST` | `/api/websites/site/directories` | Update website root and public directories |
| `GET` | `/api/websites/site/health` | GET /api/websites/site/health |
| `GET` | `/api/websites/site/logs` | GET /api/websites/site/logs |
| `POST` | `/api/websites/site/logs-clear` | POST /api/websites/site/logs-clear |
| `GET` | `/api/websites/site/logs-tail` | GET /api/websites/site/logs-tail |
| `POST` | `/api/websites/site/maintenance` | POST /api/websites/site/maintenance |
| `GET`, `POST` | `/api/websites/site/php` | GET /api/websites/site/php |
| `POST` | `/api/websites/site/preset` | POST /api/websites/site/preset |
| `POST` | `/api/websites/site/reset-default` | POST /api/websites/site/reset-default |
| `POST` | `/api/websites/site/revert` | POST /api/websites/site/revert |
| `GET` | `/api/websites/site/revisions` | GET /api/websites/site/revisions |
| `POST` | `/api/websites/site/rollback` | POST /api/websites/site/rollback |
| `POST` | `/api/websites/site/save` | POST /api/websites/site/save |
| `GET` | `/api/websites/site/size` | GET /api/websites/site/size |
| `POST` | `/api/websites/site/toggle` | POST /api/websites/site/toggle |
| `GET` | `/api/websites/sites` | GET /api/websites/sites |
| `GET` | `/api/websites/ssl-suite/get` | GET /api/websites/ssl-suite/get |
| `POST` | `/api/websites/ssl-suite/set` | POST /api/websites/ssl-suite/set |
| `GET`, `POST` | `/api/websites/ssl/auto-renew` | GET /api/websites/ssl/auto-renew |
| `GET` | `/api/websites/ssl/cert` | GET /api/websites/ssl/cert |
| `GET` | `/api/websites/ssl/certs` | GET /api/websites/ssl/certs |
| `GET` | `/api/websites/ssl/expiring` | GET /api/websites/ssl/expiring |
| `POST` | `/api/websites/ssl/issue` | POST /api/websites/ssl/issue |
| `POST` | `/api/websites/ssl/renew` | POST /api/websites/ssl/renew |
| `POST` | `/api/websites/ssl/renew-all` | POST /api/websites/ssl/renew-all |
| `POST` | `/api/websites/ssl/settings` | POST /api/websites/ssl/settings |
| `POST` | `/api/websites/supervisor/create-venv` | POST /api/websites/supervisor/create-venv |
| `POST` | `/api/websites/supervisor/delete` | POST /api/websites/supervisor/delete |
| `GET`, `POST` | `/api/websites/supervisor/env` | GET /api/websites/supervisor/env |
| `POST` | `/api/websites/supervisor/install-deps` | POST /api/websites/supervisor/install-deps |
| `GET` | `/api/websites/supervisor/list` | GET /api/websites/supervisor/list |
| `GET` | `/api/websites/supervisor/logs-tail` | GET /api/websites/supervisor/logs-tail |
| `POST` | `/api/websites/supervisor/restart` | POST /api/websites/supervisor/restart |
| `GET` | `/api/websites/supervisor/scan-package` | GET /api/websites/supervisor/scan-package |
| `POST` | `/api/websites/supervisor/start` | POST /api/websites/supervisor/start |
| `GET` | `/api/websites/supervisor/status` | GET /api/websites/supervisor/status |
| `POST` | `/api/websites/supervisor/stop` | POST /api/websites/supervisor/stop |
| `GET`, `POST` | `/api/websites/traffic-limit` | GET /api/websites/traffic-limit |
| `GET`, `POST` | `/api/websites/vhost/default-site` | GET /api/websites/vhost/default-site |

## 6. Troubleshooting

| Symptom / Error | Resolution |
| --- | --- |
| Nginx conflict guard error on save | Duplicate `server_name`, `default_server`, or `limit_req_zone` detected across `/etc/nginx/sites-enabled/` and `/etc/nginx/conf.d/`. Deduplicate and re-apply. |
| Let's Encrypt HTTP-01 issuance fails | Verify DNS `A` record resolves to this node, port `80/tcp` is open in UFW/cloud firewall, and no conflicting proxy intercepts `/.well-known/acme-challenge/`. |
| 502 Bad Gateway | Verify upstream container/app port or PHP-FPM pool service is running on the node and inspect `/var/log/nginx/error.log`. |

## 7. Known Caveats

- Version/registry mismatch: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, stale `install_requirements: ["nginx", "certbot", "php-fpm"]` vs `["nginx", "php-fpm"]` on disk), `modules/CHANGELOG.md` (`1.4.0`).
- `releases/websites/1.2.0/` exists; verify signature status before strict signed installs.

## 8. Related Guides

- `panel-core/docs/user/infrastructure-workflows.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
- `panel-core/docs/user/end-to-end-journeys.md`
