---
id: operator-runbook-deployment
cluster: novus-os
category: panel-core-panel-core-operators
order: 10
status: active
version: 0.12.1-dev
title: Регламент — развертывание и службы
description: 'Эксплуатационный регламент Day-0/Day-1 для служб systemd, шаблонов Nginx, режима только PostgreSQL, проверок работоспособности и безопасных перезапусков.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/deployment-and-services.md
managed_by: sync_private_docs
---
# Регламент: развертывание и службы

- **Предварительные требования:** чистая установка через `novus-installer` (`v0.2.4-dev`) или ручное извлечение релиза из `deploy/release/build_go_release.sh`.
- **Риск:** низкий (проверка только для чтения) / средний (перезапуск служб прерывает активные WebSocket PTY-сессии).

## 1. Реестр служб и сокетов

| Служба | Пользователь | Адрес прослушивания | Ключевые файлы |
| --- | --- | --- | --- |
| `novus-panel.service` | `novus` | `127.0.0.1:18087` (установщик) / `127.0.0.1:18080` (шаблон) | `/etc/novus/secrets/novus-panel.env`, `LoadCredential=master.sealed:...`, `/var/lib/novus-panel` |
| `novus-id.service` | `novus_id` | `127.0.0.1:18086` (обязательно loopback) | `/etc/novus/secrets/novus-id.env`, `/etc/novus/id-go/active.pem`, `ExecStartPre=... --check` |
| `novus-agent.service` | `root` | `127.0.0.1:9443` / `:9443` gRPC, `127.0.0.1:8080` HTTP, `:2022` SFTP | `/etc/novus/novus-agent.env`, `/etc/novus/agent.yaml`, `/etc/novus/tls/` |
| `nginx.service` | `www-data` | `:80`, `:443` | `deploy/templates/novus-panel.nginx.conf`, `novus-id.nginx.conf` |
| `postgresql.service` | `postgres` | `/var/run/postgresql:5432` | `novus_os`, `novus_id`, `novus_sd` |

## 2. Чистый режим только PostgreSQL

Клиентская MariaDB (`PAYLOAD_DB_*`) **необязательна**. При развертывании без размещенных клиентских баз данных MariaDB оставьте все переменные `PAYLOAD_DB_*` незаданными; `novus-panel` и `novus-id` работают исключительно на PostgreSQL 18.

## 3. Предварительная проверка и безопасный перезапуск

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

## 4. Проверка

```bash
sudo systemctl is-active novus-id novus-panel novus-agent nginx postgresql
curl -sfS -H "Host: panel.domain.com" http://127.0.0.1:18087/api/health
curl -sfS http://127.0.0.1:18086/health
curl -sfS http://127.0.0.1:8080/api/v1/health
curl -s -o /dev/null -w "%{http_code}\n" https://id.domain.com/health  # expect 404
```

## 5. Откат

Если обновление бинарных файлов не проходит `--check` или `/api/health`, восстановите предыдущие бинарные файлы `/usr/local/bin/novus-panel` и `/usr/local/bin/novus-id`, проверьте права доступа (`0755`) и выполните `systemctl restart novus-id novus-panel`.
