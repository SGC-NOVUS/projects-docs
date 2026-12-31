---
id: installer-rollback
cluster: novus-os
category: installer-installer-operations
order: 90
status: active
version: 0.2.4-dev
title: Откат и ручная очистка
description: 'Точное поведение отката при сбое установки (softCleanup и no-op hardCleanup), перечень сохраняемых артефактов на хосте и полная инструкция по ручному удалению/переустановке.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/ROLLBACK.md
managed_by: sync_private_docs
---
# Откат и ручная очистка

`novus-installer` использует **неразрушающую политику отката**, предназначенную для защиты совместно размещенных сайтов, баз данных и TLS-сертификатов. В нем **нет** встроенных подкоманд CLI `--uninstall`, `--upgrade` или `--repair`.

## Автоматическое поведение отката при сбое

При сбое шага или отмене контекста установщика:

1. **Хуки отката отдельных шагов выполняются только в том случае, если хотя бы один завершенный шаг зарегистрировал обработчик `Rollback`.** В `v0.2.4-dev` только **два** шага определяют хуки отката:
   - Шаг 8 (**обратный прокси Nginx и SSL**): удаляет сгенерированную конфигурацию сайта Nginx.
   - Шаг 18 (**канонический манифест загрузки**): удаляет `/etc/novus/manifest.json`.
   *(Если сбой происходит до завершения шага 8, хуки отката шагов не срабатывают, хотя `softCleanup()` запускается при вызове из пути неудачного отката.)*
2. **`softCleanup()` удаляет определенные артефакты развертывания Go:**
   - Останавливает `novus-panel`, `novus-id` и `novus-agent`.
   - Удаляет `/usr/local/bin/{novus-panel,novus-id,novus-agent}`, их unit-файлы systemd, сгенерированные файлы `.env`, `/etc/novus/agent.yaml`, `/etc/novus/manifest.json` и сгенерированный файл/символическую ссылку сайта Nginx.
3. **`hardCleanup()` (режим `--dev`) намеренно является пустой операцией (no-op):** он сохраняет системные пакеты (`nginx`, `postgresql`, `certbot`, `fail2ban`), чтобы откат не нарушил работу совместно размещенных нагрузок.
4. **Базы данных никогда не удаляются автоматически.**

## Артефакты, сохраняемые при автоматическом откате

Следующие элементы **не** удаляются при автоматическом откате и должны очищаться вручную, если требуется начать с чистого листа:

- `/etc/novus/tls/` (внутренний mTLS CA на базе ECDSA P-256 и конечные сертификаты)
- `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf`
- `/etc/novus/installer-audit.log`
- `/root/.secrets/certbot/cloudflare.ini` и `/etc/letsencrypt/live/<domain>/`
- `/etc/novus/ssl/<domain>.{crt,key}`
- `/opt/novus-deploy/`, `/var/lib/novus-panel/` и `/var/lib/novus/volumes/`
- Кластер PostgreSQL, базы данных (`novus_os`, `novus_id`, `novus_sd`) и роли (`novus_panel`, `novus_id`, `novus`)
- Системные пользователи Linux `novus` и `novus_id`
- Системные пакеты, установленные через APT (`nginx`, `postgresql`, `fail2ban`, `ufw`, `certbot` и т. д.)

## Полная процедура ручной очистки и удаления

> **Предупреждение:** эта процедура безвозвратно удаляет базы данных NOVUS-OS, ключи и локальные данные панели. Сначала создайте резервную копию `/etc/novus/` и баз данных PostgreSQL, если вам может потребоваться восстановление.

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

Удаляйте `/var/lib/novus/volumes/` и `/www/sites/` только в том случае, если действительно намерены удалить все управляемые контейнеры, игровые серверы, веб-сайты и постоянные тома.

## Повторная установка после частичного сбоя

Если предыдущий запуск завершился сбоем на промежуточном этапе:

1. Изучите `/etc/novus/installer-audit.log` и устраните первопричину (например, DNS-запись, межсетевой экран внешней БД, выбор на шаге 16).
2. Выполните описанные выше шаги ручной очистки, если нужны новые ключи/CA/базы данных; в противном случае аккуратно используйте существующие ключи (учтите: `/etc/novus/tls/ca.crt`, `node.kek` и `active.pem` пропускаются, если они уже существуют).
3. Запустите `novus-installer --dev --listen 127.0.0.1:8080`, если Nginx уже занял порты `80`/`443`.
