---
id: module-websites-technical-spec
cluster: novus-os
category: modules-modules-websites
order: 50
status: active
version: 1.2.0
title: "Веб-сайты, виртуальные хосты Nginx, PHP-FPM и SSL — техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность домена Go, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релиза для модуля websites."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/technical-spec.md
managed_by: sync_private_docs
---
# Веб-сайты, виртуальные хосты Nginx, PHP-FPM и SSL — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `websites` |
| **Версия (`module.json` на диске)** | `1.2.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `infrastructure` / `is_core=false` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Websites\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — актуальная среда выполнения: Go `1.27`)* |
| **Устанавливается при первичной настройке** | `true` (`nginx`, `php-fpm`) |
| **Слот интерфейса** | Боковая панель (`route: /websites`, `icon: globe`, `order: 4`, `label: sidebar.websites`) |
| **Зависимости** | `files` (>=1.0.0) |
| **Артефакты релиза (`releases/websites/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, NO-sig); `1.2.0` (tar.gz, sha256, NO-sig) |

## 2. Владение на уровне Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go Control-Plane)
- **Домен(ы) Go:** `internal/domains/runtime` (99 путей `/api/websites/*` + 10 путей `/api/sites/*` = 109 путей OpenAPI)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **109 путей**, **125 операций**

## 3. Объявленные разрешения

- `platform.websites.read`
- `platform.websites.manage`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (14 файлов)

- `Controllers/WebsitesController.php`
- `Modules/WebsitesVHosts/Http/controllers.php`
- `Modules/WebsitesVHosts/Providers/platform_websites.php`
- `Modules/WebsitesVHosts/Routes/api.php`
- `Modules/WebsitesVHosts/Services/runtime_services.php`
- `Services/Network/PortMappingService.php`
- `Services/Network/SiteProvisioningService.php`
- `Services/Network/TraefikLabelBuilder.php`
- `Services/Websites/NginxManager.php`
- `Services/Websites/PhpFpmManager.php`
- `Services/Websites/PhpIniService.php`
- `Services/Websites/SslManager.php`
- `Services/Websites/SudoIO.php`
- `Services/Websites/WebsiteRuntimeService.php`

### `src/Frontend/` (8 файлов)

- `Websites/routes.ts`
- `Websites/style.css`
- `Websites/components/WebsitesDnsTab.vue`
- `Websites/components/WebsitesPhpTab.vue`
- `Websites/components/WebsitesSitesTab.vue`
- `Websites/components/WebsitesSslTab.vue`
- `Websites/components/useWebsitesContext.js`
- `Websites/views/WebsitesIndex.vue`

### `database/` (0 файлов)

*(нет)*

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Активная матрица эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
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
| `POST` | `/api/websites/site/aliases` | Обновить псевдонимы домена веб-сайта на конкретном узле |
| `POST` | `/api/websites/site/clear-cache` | POST /api/websites/site/clear-cache |
| `POST` | `/api/websites/site/clone` | POST /api/websites/site/clone |
| `POST` | `/api/websites/site/config/raw` | Применить необработанную конфигурацию веб-сайта на конкретном узле |
| `POST` | `/api/websites/site/create` | POST /api/websites/site/create |
| `POST` | `/api/websites/site/delete` | POST /api/websites/site/delete |
| `POST` | `/api/websites/site/directories` | Обновить корневую и публичную директории веб-сайта |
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

## 6. Примечания по валидации и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия файлов `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 (идентификатор ключа `sgc-novus-modules`) перед выполнением строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения и особенности данного модуля:

- Расхождение версий и реестра: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, устаревшее поле `install_requirements: ["nginx", "certbot", "php-fpm"]` против `["nginx", "php-fpm"]` на диске), `modules/CHANGELOG.md` (`1.4.0`).
- Каталог `releases/websites/1.2.0/` существует; проверьте статус подписи перед строгой установкой подписанных пакетов.
