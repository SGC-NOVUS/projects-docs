---
id: agent-core-troubleshooting
cluster: novus-os
category: agent-core-agent-core-operations
order: 110
status: active
version: 0.8.1-dev
title: "Устранение неполадок Agent-Core"
description: "Оперативное руководство по диагностике с использованием novus-grpc-probe, journalctl, проверок привязки, верификации mTLS, исправления рассинхронизации времени и устранения конфликтов Nginx."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/TROUBLESHOOTING.md
managed_by: sync_private_docs
---
# Устранение неполадок Agent-Core

## Основные диагностические команды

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

## Типичные проблемы и решения

### 1. Служба постоянно перезапускается под systemd

- Проверьте `journalctl -u novus-agent` на наличие ошибок запуска:
  - `grpc_client_ca_read_failed` / `grpc_client_ca_invalid`: убедитесь, что `NOVUS_AGENT_GRPC_CLIENT_CA` указывает на доступный для чтения PEM-пакет.
  - `grpc_mtls_server_keypair_invalid` / `grpc_server_keypair_invalid`: убедитесь, что сертификат и ключ соответствуют друг другу и доступны для чтения.
  - `upload_https_listener_config_incomplete`: либо задайте все 4 переменные `NOVUS_AGENT_UPLOAD_*`, либо оставьте все 4 незаданными.
  - `upload_tls_key_permissions_insecure`: выполните `chmod 0600` для `NOVUS_AGENT_UPLOAD_TLS_KEY`.
- Убедитесь, что `WatchdogSec=30` соответствует `Type=notify` (а не `Type=simple`, если вы ожидаете контроль готовности через systemd).

### 2. Ошибки проверки подписи / расхождение часов / отклонение повтора

- Проверьте синхронизацию NTP на обоих узлах — `novus-panel` и `novus-agent` (`timedatectl status`). Окно допустимого расхождения времени по умолчанию составляет `±15s` (`NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS`).
- Убедитесь, что `x-panel-uuid` совпадает с `panel_uuid`, возвращаемым командой `sudo novus-agent pairing-status`.
- Если ротация главного секрета прошла несогласованно, проверьте `/etc/novus/agent.yaml` и запечатанные учётные данные узла внутри `novus-panel`.

### 3. `NOVUS_AGENT_STATE_ENCRYPTION_KEY` / ошибка загрузки состояния

- Примечание: устаревший текст ошибки упоминает «config» — помните, что у `novus-agent` нет YAML-файла конфигурации; задайте `NOVUS_AGENT_STATE_ENCRYPTION_KEY` в `/etc/novus/novus-agent.env` и восстановите соответствующий ключ при переносе `/etc/novus/agent.yaml`.

### 4. RPC `NovusFileSystem` возвращает `Unimplemented`

- В `NovusFileSystem` реализован только `ReadFileStream`. Переключите вызовы клиента на `NovusRuntimeSurface.Vfs*` или `ContainerFs*`.

### 5. Защита от конфликтов Nginx отклоняет применение vhost

- Прочитайте сообщение об ошибке с указанием конфликтующих `server_name`, `default_server` или `limit_req_zone`.
- Найдите дубликаты в активных конфигурациях: `sudo grep -rn "server_name\|default_server\|limit_req_zone" /etc/nginx/sites-enabled/ /etc/nginx/conf.d/`.
- Удалите или дедуплицируйте конфликтующую директиву, выполните `sudo nginx -t` и повторно примените конфигурацию из `novus-panel`.

### 6. `UpdateAgent` завершается с `unsupported_platform` или ошибкой контрольной суммы

- Самообновление поддерживается только на `linux/amd64` и `linux/arm64`.
- Проверьте исходящий HTTPS-доступ к GitHub Releases и свободное место в `/usr/local/bin/` (механизм обновления сохраняет резервную копию `.bak` для отката перед заменой бинарного файла).

### 7. Зонд мониторинга `ping` завершается сбоем

- Убедитесь, что системный бинарный файл `ping` установлен и для демона на узле разрешены исходящие ICMP-запросы/привилегии (`capabilities`).
