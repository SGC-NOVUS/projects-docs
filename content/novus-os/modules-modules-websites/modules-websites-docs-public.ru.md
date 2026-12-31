---
id: module-websites-public
cluster: novus-os
category: modules-modules-websites
order: 20
status: active
version: 1.2.0
title: Веб-сайты, виртуальные хосты Nginx, PHP-FPM и SSL — публичная сводка
description: 'Полное управление жизненным циклом классических сайтов на уровне хоста (`/www/sites`) и контейнеризованных веб-приложений (`/var/lib/novus/volumes/web`, символическая ссылка `/www/containers`): 24 встроенных...'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/public.en.md
managed_by: sync_private_docs
---
# Веб-сайты, виртуальные хосты Nginx, PHP-FPM и SSL

- **ID модуля:** `websites`
- **Статус:** Активен (Go Control-Plane)
- **Версия:** `1.2.0` (реестр: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 109 путей (125 операций)

## Сводка

Полное управление жизненным циклом классических сайтов на уровне хоста (`/www/sites`) и контейнеризованных веб-приложений (`/var/lib/novus/volumes/web`, символическая ссылка `/www/containers`): 24 встроенных пресета Nginx, защита от конфликтов Nginx v0.8.1-dev, SSL-сертификаты Let's Encrypt HTTP-01 / Cloudflare DNS-01 / пользовательские PEM (автопродление каждые 12 ч), обратные прокси, перенаправления, настройка среды PHP-FPM, фоновые приложения Supervisor, Basic Auth и усиление безопасности, история ревизий и откат vhost, а также записи Cloudflare DNS.

## Возможности

- Создание, просмотр, настройка, смена корневого каталога (webroot), хранение истории и откат vhost, а также удаление веб-сайтов (`/api/websites/*`, 99 путей) и упрощённых вспомогательных операций (`/api/sites/*`, 10 путей).
- Выбор из **24 встроенных пресетов Nginx** и настройка маршрутов обратного прокси, очистки кэша, перенаправлений 301/302, помощника punycode, режима обслуживания, страниц ошибок и autoindex.
- Выпуск, загрузка и продление TLS-сертификатов (Let's Encrypt HTTP-01, Cloudflare DNS-01 или пользовательский PEM) с управлением набором TLS.
- Настройка версии PHP-FPM, расширений и переопределений INI; управление фоновыми приложениями Supervisor; настройка Basic Auth, защиты от хотлинкинга, запрета исполнения, `open_basedir` и лимитов трафика.
- Управление записями Cloudflare DNS (`A`, `AAAA`, `CNAME`, `TXT`), статусом проксирования и проверкой.

## Текущие ограничения и примечания

- Расхождение версий и реестра: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, устаревшее значение `install_requirements: ["nginx", "certbot", "php-fpm"]` вместо `["nginx", "php-fpm"]` на диске), `modules/CHANGELOG.md` (`1.4.0`).
- Каталог `releases/websites/1.2.0/` существует; проверьте статус подписи перед строгой установкой с проверкой подписей.

## Разрешения

- `platform.websites.read`
- `platform.websites.manage`
