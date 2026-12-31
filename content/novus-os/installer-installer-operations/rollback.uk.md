---
id: installer-rollback
cluster: novus-os
category: installer-installer-operations
order: 90
status: active
version: 0.2.4-dev
title: Відкат і ручне очищення
description: 'Точна поведінка відкату в разі збою інсталяції (softCleanup і no-op hardCleanup), перелік артефактів, що залишаються на хості, і повна інструкція з ручного видалення/перевстановлення.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/ROLLBACK.md
managed_by: sync_private_docs
---
# Відкат і ручне очищення

`novus-installer` використовує **неруйнівну політику відкату**, призначену для захисту спільно розміщених сайтів, баз даних і TLS-сертифікатів. Він **не** має вбудованих підкоманд CLI `--uninstall`, `--upgrade` або `--repair`.

## Автоматична поведінка відкату в разі збою

У разі збою кроку або скасування контексту інсталятора:

1. **Хуки відкату окремих кроків виконуються лише тоді, коли принаймні один завершений крок зареєстрував обробник `Rollback`.** У `v0.2.4-dev` лише **два** кроки визначають хуки відкату:
   - Крок 8 (**зворотний проксі Nginx і SSL**): видаляє згенеровану конфігурацію сайту Nginx.
   - Крок 18 (**канонічний маніфест завантаження**): видаляє `/etc/novus/manifest.json`.
   *(Якщо збій стається до завершення кроку 8, хуки відкату кроків не спрацьовують, хоча `softCleanup()` запускається під час виклику зі шляху невдалого відкату.)*
2. **`softCleanup()` видаляє окремі артефакти розгортання Go:**
   - Зупиняє `novus-panel`, `novus-id` і `novus-agent`.
   - Видаляє `/usr/local/bin/{novus-panel,novus-id,novus-agent}`, їхні unit-файли systemd, згенеровані файли `.env`, `/etc/novus/agent.yaml`, `/etc/novus/manifest.json` та згенерований файл/символічне посилання сайту Nginx.
3. **`hardCleanup()` (режим `--dev`) навмисно є порожньою операцією (no-op):** він зберігає системні пакети (`nginx`, `postgresql`, `certbot`, `fail2ban`), щоб відкат не пошкодив спільно розміщені навантаження.
4. **Бази даних ніколи не видаляються автоматично.**

## Артефакти, що зберігаються під час автоматичного відкату

Наступні елементи **не** видаляються автоматичним відкатом і мають бути очищені вручну, якщо потрібно почати з чистого стану:

- `/etc/novus/tls/` (внутрішній mTLS CA на базі ECDSA P-256 і кінцеві сертифікати)
- `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf`
- `/etc/novus/installer-audit.log`
- `/root/.secrets/certbot/cloudflare.ini` та `/etc/letsencrypt/live/<domain>/`
- `/etc/novus/ssl/<domain>.{crt,key}`
- `/opt/novus-deploy/`, `/var/lib/novus-panel/` і `/var/lib/novus/volumes/`
- Кластер PostgreSQL, бази даних (`novus_os`, `novus_id`, `novus_sd`) та ролі (`novus_panel`, `novus_id`, `novus`)
- Системні користувачі Linux `novus` і `novus_id`
- Системні пакети, установлені через APT (`nginx`, `postgresql`, `fail2ban`, `ufw`, `certbot` тощо)

## Повна процедура ручного очищення та видалення

> **Попередження:** ця процедура назавжди видаляє бази даних NOVUS-OS, ключі та локальні дані панелі. Спочатку створіть резервну копію `/etc/novus/` і баз даних PostgreSQL, якщо вам може знадобитися відновлення.

```bash
# 1. Stop and disable services
systemctl disable --now novus-panel novus-id novus-agent 2>/dev/null || true

# 2. Remove systemd units and drop-ins
rm -f /etc/systemd/system/novus-panel.service \
      /etc/systemd/system/novus-id.service \
      /etc/systemd/system/novus-agent.service
rm -rf /etc/systemd/system/novus-agent.service.d
systemctl daemon-reload

# 3. Remove binaries and deployment bundle
rm -f /usr/local/bin/novus-panel /usr/local/bin/novus-id /usr/local/bin/novus-agent
rm -rf /opt/novus-deploy

# 4. Remove Nginx site configuration and reload
rm -f /etc/nginx/sites-enabled/novus-installer.conf /etc/nginx/sites-available/novus-installer.conf
nginx -t && systemctl reload nginx || true

# 5. Remove NOVUS configuration, secrets, and TLS material
rm -rf /etc/novus /var/lib/novus-panel

# 6. Drop databases and roles (LOCAL PostgreSQL ONLY — verify names first!)
sudo -u postgres psql <<'SQL'
DROP DATABASE IF EXISTS novus_os;
DROP DATABASE IF EXISTS novus_id;
DROP DATABASE IF EXISTS novus_sd;
DROP ROLE IF EXISTS novus_panel;
DROP ROLE IF EXISTS novus_id;
DROP ROLE IF EXISTS novus;
SQL

# 7. Optional: remove system users (only if no files remain owned by them)
userdel novus 2>/dev/null || true
userdel novus_id 2>/dev/null || true

# 8. Clean temporary download files
rm -f /tmp/novus-agent /tmp/novus-panel-go.tar.gz /tmp/novus_pg_setup.sql
rm -rf /tmp/novus_panel_extract
```

Видаляйте `/var/lib/novus/volumes/` і `/www/sites/` лише тоді, коли справді маєте намір видалити всі керовані контейнери, ігрові сервери, вебсайти та постійні томи.

## Повторне встановлення після часткового збою

Якщо попередній запуск зазнав збою посеред виконання:

1. Перевірте `/etc/novus/installer-audit.log` і усуньте першопричину (наприклад, DNS-запис, брандмауер зовнішньої БД, вибір на кроці 16).
2. Виконайте наведені вище кроки ручного очищення, якщо потрібні нові ключі/CA/бази даних; інакше обережно повторно використовуйте наявні ключі (зауважте: `/etc/novus/tls/ca.crt`, `node.kek` і `active.pem` пропускаються, якщо вже існують).
3. Запустіть `novus-installer --dev --listen 127.0.0.1:8080`, якщо Nginx уже зайняв порти `80`/`443`.
