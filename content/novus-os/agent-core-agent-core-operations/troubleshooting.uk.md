---
id: agent-core-troubleshooting
cluster: novus-os
category: agent-core-agent-core-operations
order: 110
status: active
version: 0.8.1-dev
title: "Усунення несправностей Agent-Core"
description: "Оперативний посібник із діагностики за допомогою novus-grpc-probe, journalctl, перевірок прив'язки, верифікації mTLS, виправлення розсинхронізації часу й усунення конфліктів Nginx."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/TROUBLESHOOTING.md
managed_by: sync_private_docs
---
# Усунення несправностей Agent-Core

## Основні діагностичні команди

```bash
# Service health and structured audit logs
sudo systemctl status novus-agent --no-pager
sudo journalctl -u novus-agent -n 120 --no-pager

# Read-only pairing state & binary version
sudo novus-agent pairing-status
novus-agent version

# Loopback HTTP health
curl -i http://127.0.0.1:8080/api/v1/health

# Unix socket permissions
ls -la /run/novus/agent.sock

# End-to-end signed gRPC probe (adjust paths/secrets from your secret store)
novus-grpc-probe \
  -endpoint 127.0.0.1:9443 \
  -panel-uuid "<PANEL_UUID>" \
  -master-secret "<SHARED_SECRET>" \
  -mode all \
  -tls-ca /etc/novus/tls/ca.crt \
  -tls-server-name localhost \
  -tls-client-cert /etc/novus/tls/panel-client.crt \
  -tls-client-key /etc/novus/tls/panel-client.key \
  -insecure=false
```

## Типові проблеми та вирішення

### 1. Служба постійно перезапускається під systemd

- Перевірте `journalctl -u novus-agent` на наявність помилок запуску:
  - `grpc_client_ca_read_failed` / `grpc_client_ca_invalid`: переконайтеся, що `NOVUS_AGENT_GRPC_CLIENT_CA` вказує на доступний для читання PEM-пакет.
  - `grpc_mtls_server_keypair_invalid` / `grpc_server_keypair_invalid`: переконайтеся, що сертифікат і ключ відповідають один одному та доступні для читання.
  - `upload_https_listener_config_incomplete`: або задайте всі 4 змінні `NOVUS_AGENT_UPLOAD_*`, або залиште всі 4 незаданими.
  - `upload_tls_key_permissions_insecure`: виконайте `chmod 0600` для `NOVUS_AGENT_UPLOAD_TLS_KEY`.
- Переконайтеся, що `WatchdogSec=30` відповідає `Type=notify` (а не `Type=simple`, якщо ви очікуєте контроль готовності через systemd).

### 2. Помилки перевірки підпису / розбіжність годинників / відхилення повтору

- Перевірте синхронізацію NTP на обох вузлах — `novus-panel` і `novus-agent` (`timedatectl status`). Типове вікно допустимої розбіжності часу становить `±15s` (`NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS`).
- Переконайтеся, що `x-panel-uuid` збігається з `panel_uuid`, який повертає команда `sudo novus-agent pairing-status`.
- Якщо ротація головного секрету відбулася неузгоджено, перевірте `/etc/novus/agent.yaml` і запечатані облікові дані вузла всередині `novus-panel`.

### 3. `NOVUS_AGENT_STATE_ENCRYPTION_KEY` / помилка завантаження стану

- Примітка: застарілий текст помилки згадує «config» — пам'ятайте, що `novus-agent` не має YAML-файлу конфігурації; задайте `NOVUS_AGENT_STATE_ENCRYPTION_KEY` у `/etc/novus/novus-agent.env` і відновіть відповідний ключ під час перенесення `/etc/novus/agent.yaml`.

### 4. RPC `NovusFileSystem` повертає `Unimplemented`

- У `NovusFileSystem` реалізовано лише `ReadFileStream`. Перемкніть виклики клієнта на `NovusRuntimeSurface.Vfs*` або `ContainerFs*`.

### 5. Захист від конфліктів Nginx відхиляє застосування vhost

- Прочитайте повідомлення про помилку із зазначенням конфліктних `server_name`, `default_server` або `limit_req_zone`.
- Знайдіть дублікати в активних конфігураціях: `sudo grep -rn "server_name\|default_server\|limit_req_zone" /etc/nginx/sites-enabled/ /etc/nginx/conf.d/`.
- Видаліть або дедуплікуйте конфліктну директиву, виконайте `sudo nginx -t` і повторно застосуйте конфігурацію з `novus-panel`.

### 6. `UpdateAgent` завершується з `unsupported_platform` або помилкою контрольної суми

- Самооновлення підтримується лише на `linux/amd64` і `linux/arm64`.
- Перевірте вихідний HTTPS-доступ до GitHub Releases і вільне місце в `/usr/local/bin/` (механізм оновлення зберігає резервну копію `.bak` для відкату перед заміною бінарного файлу).

### 7. Зонд моніторингу `ping` завершується збоєм

- Переконайтеся, що системний бінарний файл `ping` встановлено і для демона на вузлі дозволені вихідні ICMP-запити/привілеї (`capabilities`).
