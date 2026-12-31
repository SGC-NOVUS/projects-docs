---
id: module-websites-manual
cluster: novus-os
category: modules-modules-websites
order: 40
status: active
version: 1.2.0
title: "Веб-сайты, виртуальные хосты Nginx, PHP-FPM и SSL — руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля websites."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/manual.md
managed_by: sync_private_docs
---
# Веб-сайты, виртуальные хосты Nginx, PHP-FPM и SSL — руководство пользователя и оператора

> **Статус:** Активен (Go Control-Plane) · **ID модуля:** `websites` · **Версия:** `1.2.0`

## 1. Обзор

Полное управление жизненным циклом классических веб-сайтов на уровне хоста (`/www/sites`) и контейнеризированных веб-приложений (`/var/lib/novus/volumes/web`, символическая ссылка `/www/containers`): 24 встроенных пресета Nginx, защита от конфликтов Nginx версии v0.8.1-dev, SSL-сертификаты Let's Encrypt HTTP-01 / Cloudflare DNS-01 / пользовательские PEM (автопродление каждые 12 ч), обратные прокси, перенаправления, настройка среды выполнения PHP-FPM, фоновые приложения Supervisor, базовая аутентификация и усиление безопасности, история ревизий и откат виртуальных хостов, а также DNS-записи Cloudflare.

## 2. Необходимые разрешения и сопоставление ролей

### Активные разрешения Go Runtime (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.site.manage` (`admin`, `global_admin`, `system_admin`, `server_admin`, `operator`)

> **Примечание о начальном заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных привилегий**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.websites.read`
- `platform.websites.manage`

Конфиденциальные изменяющие операции могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. **Сначала создайте DNS-записи:** Направьте `site.domain.com` (и при необходимости `www.site.domain.com`) на IP-адрес целевого узла.
2. **Добавьте веб-сайт:** Откройте **Инфраструктура -> Веб-сайты -> Добавить сайт** (**Infrastructure -> Websites -> Add Website**), укажите основной домен, псевдонимы, среду выполнения (статика / PHP / прокси / целевой контейнер) и пресет Nginx.
3. **Включите SSL:** Откройте вкладку **SSL** и выпустите сертификат Let's Encrypt HTTP-01 (требуется доступный TCP `80`), Cloudflare DNS-01 (требуется API-токен) или вставьте пользовательский PEM-сертификат и ключ.
4. **Усильте защиту и настройте параметры:** Включите HTTP Basic Auth, запрет выполнения в каталогах загрузок, `open_basedir` и подходящие лимиты PHP-FPM/INI.
5. **Проверьте работу и при необходимости выполните откат:** Проверьте `https://site.domain.com` и настройте HTTP-пробу мониторинга. Используйте вкладку **История** (**History**), чтобы откатить любое некорректное изменение виртуального хоста.

## 4. Переменные окружения и параметры среды выполнения

- `CLOUDFLARE_API_TOKEN`
- `NOVUS_WEBSITE_PHP_VERSION`
- `NOVUS_WEBSITE_PHP_EXTENSIONS`
- `NOVUS_PHP_INI_MEMORY_LIMIT`
- `NOVUS_PHP_INI_UPLOAD_MAX_FILESIZE`
- `NOVUS_PHP_INI_MAX_EXECUTION_TIME`

## 5. Активные эндпоинты Control-Plane (109 путей)

Полные схемы запросов/ответов и описания компонентов приведены в [openapi.yaml](openapi.yaml).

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
| `POST` | `/api/websites/site/aliases` | Обновление доменных псевдонимов веб-сайта на конкретном узле |
| `POST` | `/api/websites/site/clear-cache` | POST /api/websites/site/clear-cache |
| `POST` | `/api/websites/site/clone` | POST /api/websites/site/clone |
| `POST` | `/api/websites/site/config/raw` | Применение исходной (raw) конфигурации веб-сайта на конкретном узле |
| `POST` | `/api/websites/site/create` | POST /api/websites/site/create |
| `POST` | `/api/websites/site/delete` | POST /api/websites/site/delete |
| `POST` | `/api/websites/site/directories` | Обновление корневого и публичного каталогов веб-сайта |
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

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| Ошибка защиты от конфликтов Nginx при сохранении | Обнаружены дублирующиеся `server_name`, `default_server` или `limit_req_zone` в `/etc/nginx/sites-enabled/` и `/etc/nginx/conf.d/`. Устраните дубликаты и примените конфигурацию повторно. |
| Сбой выпуска сертификата Let's Encrypt HTTP-01 | Убедитесь, что DNS-запись `A` указывает на этот узел, порт `80/tcp` открыт в UFW и облачном межсетевом экране, а никакой другой прокси не перехватывает `/.well-known/acme-challenge/`. |
| 502 Bad Gateway | Проверьте, запущен ли целевой контейнер/приложение или пул PHP-FPM на узле, и изучите журнал `/var/log/nginx/error.log`. |

## 7. Известные оговорки

- Несоответствие версий и реестра: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, устаревшее поле `install_requirements: ["nginx", "certbot", "php-fpm"]` вместо `["nginx", "php-fpm"]` на диске), `modules/CHANGELOG.md` (`1.4.0`).
- Каталог `releases/websites/1.2.0/` существует; проверьте статус подписи перед выполнением строгих подписанных установок.

## 8. Связанные руководства

- `panel-core/docs/user/infrastructure-workflows.md`
- `agent-core/docs/NGINX_AND_NETWORK.md`
- `panel-core/docs/user/end-to-end-journeys.md`
