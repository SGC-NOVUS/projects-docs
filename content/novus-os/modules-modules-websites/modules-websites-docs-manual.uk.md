---
id: module-websites-manual
cluster: novus-os
category: modules-modules-websites
order: 40
status: active
version: 1.2.0
title: "Вебсайти, віртуальні хости Nginx, PHP-FPM та SSL — посібник користувача та оператора"
description: "Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля websites."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/manual.md
managed_by: sync_private_docs
---
# Вебсайти, віртуальні хости Nginx, PHP-FPM та SSL — посібник користувача та оператора

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `websites` · **Версія:** `1.2.0`

## 1. Огляд

Повне керування життєвим циклом класичних вебсайтів на рівні хоста (`/www/sites`) та контейнеризованих вебзастосунків (`/var/lib/novus/volumes/web`, символічне посилання `/www/containers`): 24 вбудовані пресети Nginx, захист від конфліктів Nginx версії v0.8.1-dev, SSL-сертифікати Let's Encrypt HTTP-01 / Cloudflare DNS-01 / користувацькі PEM (автоподовження кожні 12 год), зворотні проксі, перенаправлення, налаштування середовища виконання PHP-FPM, фонові застосунки Supervisor, базова автентифікація та посилення безпеки, історія ревізій і відкат віртуальних хостів, а також DNS-записи Cloudflare.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи Go Runtime (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.site.manage` (`admin`, `global_admin`, `system_admin`, `server_admin`, `operator`)

> **Примітка щодо початкового заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових привілеїв**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.websites.read`
- `platform.websites.manage`

Конфіденційні операції зміни стану можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжої перевірки TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес

1. **Спочатку створіть DNS-записи:** Спрямуйте `site.domain.com` (і за потреби `www.site.domain.com`) на IP-адресу цільового вузла.
2. **Додайте вебсайт:** Відкрийте **Інфраструктура -> Вебсайти -> Додати сайт** (**Infrastructure -> Websites -> Add Website**), введіть основний домен, псевдоніми, середовище виконання (статика / PHP / проксі / цільовий контейнер) і пресет Nginx.
3. **Увімкніть SSL:** Відкрийте вкладку **SSL** і випустіть сертифікат Let's Encrypt HTTP-01 (потрібен доступний TCP `80`), Cloudflare DNS-01 (потрібен API-токен) або вставте користувацький PEM-сертифікат і ключ.
4. **Посильте захист і налаштуйте параметри:** Увімкніть HTTP Basic Auth, заборону виконання в каталогах завантажень, `open_basedir` та належні ліміти PHP-FPM/INI.
5. **Перевірте роботу та за потреби виконайте відкат:** Перевірте `https://site.domain.com` і налаштуйте HTTP-пробу моніторингу. Використовуйте вкладку **Історія** (**History**), щоб відкотити будь-яку некоректну зміну віртуального хоста.

## 4. Змінні середовища та параметри середовища виконання

- `CLOUDFLARE_API_TOKEN`
- `NOVUS_WEBSITE_PHP_VERSION`
- `NOVUS_WEBSITE_PHP_EXTENSIONS`
- `NOVUS_PHP_INI_MEMORY_LIMIT`
- `NOVUS_PHP_INI_UPLOAD_MAX_FILESIZE`
- `NOVUS_PHP_INI_MAX_EXECUTION_TIME`

## 5. Активні ендпоінти Control-Plane (109 шляхів)

Повні схеми запитів/відповідей та визначення компонентів дивіться в [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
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
| `POST` | `/api/websites/site/aliases` | Оновлення доменних псевдонімів вебсайту на конкретному вузлі |
| `POST` | `/api/websites/site/clear-cache` | POST /api/websites/site/clear-cache |
| `POST` | `/api/websites/site/clone` | POST /api/websites/site/clone |
| `POST` | `/api/websites/site/config/raw` | Застосування вихідної (raw) конфігурації вебсайту на конкретному вузлі |
| `POST` | `/api/websites/site/create` | POST /api/websites/site/create |
| `POST` | `/api/websites/site/delete` | POST /api/websites/site/delete |
| `POST` | `/api/websites/site/directories` | Оновлення кореневого та публічного каталогів вебсайту |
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

## 6. Усунення несправностей

| Симптом / Помилка | Рішення |
| --- | --- |
| Помилка захисту від конфліктів Nginx під час збереження | Виявлено дублікати `server_name`, `default_server` або `limit_req_zone` у `/etc/nginx/sites-enabled/` та `/etc/nginx/conf.d/`. Усуньте дублікати й застосуйте конфігурацію повторно. |
| Збій випуску сертифіката Let's Encrypt HTTP-01 | Перевірте, чи DNS-запис `A` вказує на цей вузол, чи відкритий порт `80/tcp` у UFW та хмарному міжмережевому екрані, і чи жоден сторонній проксі не перехоплює `/.well-known/acme-challenge/`. |
| 502 Bad Gateway | Перевірте, чи запущено цільовий контейнер/застосунок або пул PHP-FPM на вузлі, та перегляньте журнал `/var/log/nginx/error.log`. |

## 7. Відомі застереження

- Невідповідність версій та реєстру: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, застаріле значення `install_requirements: ["nginx", "certbot", "php-fpm"]` замість `["nginx", "php-fpm"]` на диску), `modules/CHANGELOG.md` (`1.4.0`).
- Каталог `releases/websites/1.2.0/` існує; перевірте статус підпису перед виконанням суворих підписаних установок.

## 8. Пов'язані посібники

- `panel-core/docs/user/infrastructure-workflows.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
- `panel-core/docs/user/end-to-end-journeys.md`
