---
id: operator-runbook-deployment
cluster: novus-os
category: panel-core-panel-core-operators
order: 10
status: active
version: 0.12.1-dev
title: Регламент — розгортання та служби
description: 'Експлуатаційний регламент Day-0/Day-1 для служб systemd, шаблонів Nginx, режиму лише PostgreSQL, перевірок справності та безпечних перезапусків.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/deployment-and-services.md
managed_by: sync_private_docs
---
# Регламент: розгортання та служби

- **Передумови:** чисте встановлення через `novus-installer` (`v0.2.4-dev`) або ручне розпакування релізу з `deploy/release/build_go_release.sh`.
- **Ризик:** низький (перевірка лише для читання) / середній (перезапуск служб перериває активні WebSocket PTY-сесії).

## 1. Реєстр служб і сокетів

| Служба | Користувач | Адреса прослуховування | Ключові файли |
| --- | --- | --- | --- |
| `novus-panel.service` | `novus` | `127.0.0.1:18087` (інсталятор) / `127.0.0.1:18080` (шаблон) | `/etc/novus/secrets/novus-panel.env`, `LoadCredential=master.sealed:...`, `/var/lib/novus-panel` |
| `novus-id.service` | `novus_id` | `127.0.0.1:18086` (обов’язково loopback) | `/etc/novus/secrets/novus-id.env`, `/etc/novus/id-go/active.pem`, `ExecStartPre=... --check` |
| `novus-agent.service` | `root` | `127.0.0.1:9443` / `:9443` gRPC, `127.0.0.1:8080` HTTP, `:2022` SFTP | `/etc/novus/novus-agent.env`, `/etc/novus/agent.yaml`, `/etc/novus/tls/` |
| `nginx.service` | `www-data` | `:80`, `:443` | `deploy/templates/novus-panel.nginx.conf`, `novus-id.nginx.conf` |
| `postgresql.service` | `postgres` | `/var/run/postgresql:5432` | `novus_os`, `novus_id`, `novus_sd` |

## 2. Чистий режим лише PostgreSQL

Клієнтська MariaDB (`PAYLOAD_DB_*`) **необов’язкова**. Під час розгортання без розміщених клієнтських баз даних MariaDB залиште всі змінні `PAYLOAD_DB_*` незаданими; `novus-panel` і `novus-id` працюють виключно на PostgreSQL 18.

## 3. Попередня перевірка та безпечний перезапуск

```bash
# Validate configs before restart
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel --check
sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
  /usr/local/bin/novus-id --check
sudo nginx -t

# Graceful restart (drains all 14–16 background workers)
sudo systemctl restart novus-id novus-panel
sudo systemctl reload nginx
```

## 4. Перевірка

```bash
sudo systemctl is-active novus-id novus-panel novus-agent nginx postgresql
curl -sfS -H "Host: panel.domain.com" http://127.0.0.1:18087/api/health
curl -sfS http://127.0.0.1:18086/health
curl -sfS http://127.0.0.1:8080/api/v1/health
curl -s -o /dev/null -w "%{http_code}\n" https://id.domain.com/health  # expect 404
```

## 5. Відкат

Якщо оновлення бінарних файлів не проходить `--check` або `/api/health`, відновіть попередні бінарні файли `/usr/local/bin/novus-panel` і `/usr/local/bin/novus-id`, перевірте права доступу (`0755`) і виконайте `systemctl restart novus-id novus-panel`.
