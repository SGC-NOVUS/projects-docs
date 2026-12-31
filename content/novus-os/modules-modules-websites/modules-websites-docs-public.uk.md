---
id: module-websites-public
cluster: novus-os
category: modules-modules-websites
order: 20
status: active
version: 1.2.0
title: Вебсайти, віртуальні хости Nginx, PHP-FPM і SSL — публічний огляд
description: 'Повне керування життєвим циклом класичних сайтів на рівні хоста (`/www/sites`) і контейнеризованих вебзастосунків (`/var/lib/novus/volumes/web`, символічне посилання `/www/containers`): 24 вбудовані...'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/public.en.md
managed_by: sync_private_docs
---
# Вебсайти, віртуальні хости Nginx, PHP-FPM і SSL

- **ID модуля:** `websites`
- **Статус:** Активний (Go Control-Plane)
- **Версія:** `1.2.0` (реєстр: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 109 шляхів (125 операцій)

## Огляд

Повне керування життєвим циклом класичних сайтів на рівні хоста (`/www/sites`) і контейнеризованих вебзастосунків (`/var/lib/novus/volumes/web`, символічне посилання `/www/containers`): 24 вбудовані пресети Nginx, захист від конфліктів Nginx v0.8.1-dev, SSL-сертифікати Let's Encrypt HTTP-01 / Cloudflare DNS-01 / користувацькі PEM (автоподовження кожні 12 год), зворотні проксі, переспрямування, налаштування середовища PHP-FPM, фонові застосунки Supervisor, Basic Auth і посилення безпеки, історія ревізій і відкат vhost, а також записи Cloudflare DNS.

## Можливості

- Створення, перегляд, налаштування, зміна кореневого каталогу (webroot), ведення історії та відкат vhost, а також видалення вебсайтів (`/api/websites/*`, 99 шляхів) і спрощених допоміжних операцій (`/api/sites/*`, 10 шляхів).
- Вибір із **24 вбудованих пресетів Nginx** і налаштування маршрутів зворотного проксі, очищення кешу, переспрямувань 301/302, помічника punycode, режиму обслуговування, сторінок помилок і autoindex.
- Випуск, завантаження та подовження TLS-сертифікатів (Let's Encrypt HTTP-01, Cloudflare DNS-01 або користувацький PEM) із керуванням набором TLS.
- Налаштування версії PHP-FPM, розширень і перевизначень INI; керування фоновими застосунками Supervisor; налаштування Basic Auth, захисту від хотлінкінгу, заборони виконання, `open_basedir` і лімітів трафіку.
- Керування записами Cloudflare DNS (`A`, `AAAA`, `CNAME`, `TXT`), статусом проксіювання та перевіркою.

## Поточні обмеження та примітки

- Розбіжність версій і реєстру: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, застаріле значення `install_requirements: ["nginx", "certbot", "php-fpm"]` замість `["nginx", "php-fpm"]` на диску), `modules/CHANGELOG.md` (`1.4.0`).
- Каталог `releases/websites/1.2.0/` існує; перевірте статус підпису перед суворим встановленням із перевіркою підписів.

## Дозволи

- `platform.websites.read`
- `platform.websites.manage`
