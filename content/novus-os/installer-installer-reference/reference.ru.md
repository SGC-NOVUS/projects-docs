---
id: installer-reference
cluster: novus-os
category: installer-installer-reference
order: 50
status: active
version: 0.2.4-dev
title: "Справочник установщика"
description: "Авторитетный справочник по флагам CLI, переменным окружения, профилям ресурсов systemd, портам, правилам UFW, системным пользователям и путям на хосте, создаваемым novus-installer."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/REFERENCE.md
managed_by: sync_private_docs
---
# Справочник установщика

Одностраничный технический справочник, проверенный непосредственно по `cmd/installer/main.go`, `internal/preflight/preflight.go` и `internal/orchestrator/runner.go`.

## Флаги CLI

Бинарный файл `./novus-installer` **не имеет подкоманд** и принимает четыре флага:

| Флаг | Тип | По умолчанию | Поведение |
| --- | --- | --- | --- |
| `--listen` | `string` | `:8080` | Адрес привязки HTTP для мастера установки (используйте `127.0.0.1:8080` через SSH-туннель) |
| `--dev` | `bool` | `false` | Понижает критичность ошибок предварительной проверки ОС, RAM, диска и портов (`80`/`443`) до предупреждений; root UID 0 остаётся обязательным; отключает самоудаление; откат использует пустую функцию `hardCleanup()` |
| `--dry-run` | `bool` | `false` | Имитирует команды и локальные действия (задержка `1s` на шаг); отключает самоудаление |
| `--version` | `bool` | `false` | Выводит `novus-installer <version>` (с хешем коммита и датой сборки в релизных версиях) и завершает работу |

## Переменные окружения времени выполнения

Ниже перечислены точные переменные окружения, которые считываются через `os.Getenv` в `novus-installer`:

| Переменная | Статус | По умолчанию | Назначение |
| --- | --- | --- | --- |
| `NOVUS_INSTALLER_PANEL_RELEASE_URL` | Активна | `https://github.com/SGC-NOVUS/panel/releases/latest/download/novus-panel-go-linux-{amd64,arm64}.tar.gz` | Переопределяет URL архива релиза Panel Go |
| `NOVUS_INSTALLER_AGENT_BINARY_URL` | Активна | `https://github.com/SGC-NOVUS/agent/releases/latest/download/novus-agent-linux-{amd64,arm64}` | Переопределяет URL загрузки бинарного файла Agent |
| `NOVUS_INSTALLER_GITHUB_PAT` | Активна | *(пусто)* | Резервный GitHub PAT; передаётся как `Authorization: token ...` **только** если `panelReleaseURL` содержит `api.github.com` |
| `NOVUS_INSTALLER_MODULE_REGISTRY_URL` | Активна | `https://raw.githubusercontent.com/SGC-NOVUS/modules/main/registry/index.json` | Записывается как `MODULE_REGISTRY_URL` в `/etc/novus/secrets/novus-panel.env` (резервная переменная: `MODULE_REGISTRY_URL`) |
| `NOVUS_INSTALLER_MODULE_BOOTSTRAP_POOL` | **Мёртвый код** | — | Считывается только в неиспользуемой функции `resolveInstallerModuleBootstrapPool()` (резервная переменная: `MODULE_REGISTRY_ALLOWED_MODULES`); не оказывает эффекта |

### Примечание о `NOVUS_AGENT_RESOURCE_PROFILE`

`NOVUS_AGENT_RESOURCE_PROFILE` **не** считывается из окружения процесса установщика. Шаг 14 всегда записывает `NOVUS_AGENT_RESOURCE_PROFILE="standard"` в `/etc/novus/novus-agent.env`, который обрабатывается файлом `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf`:

| Профиль | `MemoryMax` | `CPUQuota` | `TasksMax` |
| --- | --- | --- | --- |
| `tiny` | `128M` | `20%` | `1024` |
| `standard` *(по умолчанию)* | `256M` | `40%` | `2048` |
| `performance` | `512M` | `80%` | `4096` |

Чтобы изменить профиль после установки:

```bash
sudo sed -i 's/^NOVUS_AGENT_RESOURCE_PROFILE=.*/NOVUS_AGENT_RESOURCE_PROFILE="performance"/' /etc/novus/novus-agent.env
sudo systemctl daemon-reload
sudo systemctl restart novus-agent
```

## Матрица портов и правил UFW

| Порт / Протокол | Сервис | Привязка | Проверяется в preflight | Добавляется правило UFW |
| --- | --- | --- | --- | --- |
| `22/tcp` | OpenSSH | хост | Нет | `ALLOW` |
| `80/tcp` | Nginx HTTP / ACME | `0.0.0.0:80` | **Да** | `ALLOW` |
| `443/tcp` | Nginx HTTPS | `0.0.0.0:443` | **Да** | `ALLOW` |
| `8080/tcp` | Веб-интерфейс установщика *(временный)* | `--listen` (`:8080`) | Нет | Не открывается |
| `8080/tcp` | `novus-agent` HTTP/WS/пробы | `127.0.0.1:8080` | Нет | Только localhost |
| `9443/tcp` | `novus-agent` gRPC mTLS | `127.0.0.1:9443` | Нет | `ALLOW` |
| `18086/tcp` | `novus-id` OIDC HTTP | `127.0.0.1:18086` | Нет | Только localhost |
| `18087/tcp` | `novus-panel` Control-Plane HTTP | `127.0.0.1:18087` | Нет | Только localhost |
| `5432/tcp` | PostgreSQL 18 | Unix-сокет / `5432` | Нет | Только localhost (локальный режим) |

## Карта файловой системы на целевом хосте

| Путь | Права / Владелец | Описание |
| --- | --- | --- |
| `/usr/local/bin/novus-panel` | `0755 root:root` | Бинарный файл Control-Plane (встроенные SPA/PWA) |
| `/usr/local/bin/novus-id` | `0755 root:root` | Автономный бинарный файл OIDC IdP (встроенная SPA) |
| `/usr/local/bin/novus-agent` | `0755 root:root` | Бинарный файл демона хост-агента |
| `/opt/novus-deploy/{deploy,database}` | `0755` | Скрипты миграций и SQL-файлы PostgreSQL |
| `/var/lib/novus-panel/` | `0700 novus:novus` | `StateDirectory` / `WorkingDirectory` для панели |
| `/var/lib/novus/volumes/{games,service,web}` | `0755` | Канонические постоянные тома экземпляров |
| `/www/sites/` | `0755` | Классические веб-сайты на уровне хоста |
| `/etc/novus/manifest.json` | `0600` | Манифест начальной загрузки (`schema_version: "1.1"`) |
| `/etc/novus/installer-audit.log` | `0600` | Журнал аудита установщика в формате JSON Lines (без ротации) |
| `/etc/novus/agent.yaml` | `0600` | Состояние сопряжения агента, зашифрованное AES-256-GCM |
| `/etc/novus/novus-agent.env` | `0600` | Переменные окружения времени выполнения агента |
| `/etc/novus/secrets/` | `0750 root:novus` | Каталог секретов Control-Plane и IdP |
| `/etc/novus/secrets/novus-panel.env` | `0640 root:novus` | Окружение панели |
| `/etc/novus/secrets/novus-id.env` | `0640 root:novus_id` | Окружение IdP |
| `/etc/novus/secrets/master.sealed` | `0640 root:novus` | Запечатанный мастер-ключ с привязкой к оборудованию |
| `/etc/novus/secrets/master.sealed.next` | `0600` | Пустая заглушка для будущей ротации |
| `/etc/novus/secrets/module_registry_public_keys.json` | `0640 root:novus` | Встроенный ключ проверки Ed25519/RSA (`sgc-novus-modules`) |
| `/etc/novus/panel-go/node.kek` | `0600 novus:novus` | 32-байтный ключ KEK учётных данных узла в base64 |
| `/etc/novus/id-go/active.pem` | `0600 novus_id:novus_id` | Ключ подписи OIDC RSA-2048 PKCS#8 |
| `/etc/novus/tls/` | `0755` / ключи `0600` | Внутренний ЦС ECDSA P-256, сертификат/ключ агента и клиента панели |
| `/etc/novus/ssl/<domain>.{crt,key}` | `0600` | Пользовательские файлы TLS (только для SSL-режима `custom`) |
| `/root/.secrets/certbot/cloudflare.ini` | `0600` | API-токен Cloudflare DNS (только для SSL-режима `cloudflare`) |
| `/etc/nginx/sites-available/novus-installer.conf` | `0644` | Сгенерированная конфигурация виртуального хоста Nginx (символическая ссылка в `sites-enabled/`) |
| `/etc/apt/sources.list.d/pgdg.list` | `0644` | APT-источник PostgreSQL PGDG |
| `/etc/systemd/system/novus-{id,panel,agent}.service` | `0644` | Сгенерированные unit-файлы systemd |
| `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf` | `0644` | Drop-in файл квот ресурсов для `novus-agent` |

## Системные пользователи и юниты Systemd

- **`novus`** (`--system --no-create-home --shell /usr/sbin/nologin`) — запускает `novus-panel.service` с параметрами `LoadCredential=master.sealed:/etc/novus/secrets/master.sealed` и `--production`.
- **`novus_id`** (`--system --no-create-home --shell /usr/sbin/nologin`) — запускает `novus-id.service` с `ExecStartPre=/usr/local/bin/novus-id --check`.
- **`root`** — запускает `novus-agent.service` (управляет Docker, Nginx, UFW, Fail2Ban, systemd, томами VFS).
