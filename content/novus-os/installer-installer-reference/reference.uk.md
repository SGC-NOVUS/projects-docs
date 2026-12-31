---
id: installer-reference
cluster: novus-os
category: installer-installer-reference
order: 50
status: active
version: 0.2.4-dev
title: "Довідник інсталятора"
description: "Авторитетний довідник із прапорів CLI, змінних середовища, профілів ресурсів systemd, портів, правил UFW, системних користувачів і шляхів на хості, що створюються novus-installer."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/REFERENCE.md
managed_by: sync_private_docs
---
# Довідник інсталятора

Односторінковий технічний довідник, перевірений безпосередньо за `cmd/installer/main.go`, `internal/preflight/preflight.go` та `internal/orchestrator/runner.go`.

## Прапори CLI

Бінарний файл `./novus-installer` **не має підкоманд** і приймає чотири прапори:

| Прапор | Тип | За замовчуванням | Поведінка |
| --- | --- | --- | --- |
| `--listen` | `string` | `:8080` | Адреса прив'язки HTTP для майстра встановлення (використовуйте `127.0.0.1:8080` через SSH-тунель) |
| `--dev` | `bool` | `false` | Знижує критичність помилок попередньої перевірки ОС, RAM, диска та портів (`80`/`443`) до попереджень; root UID 0 залишається обов'язковим; вимикає самовидалення; відкат використовує порожню функцію `hardCleanup()` |
| `--dry-run` | `bool` | `false` | Імітує команди та локальні дії (затримка `1s` на крок); вимикає самовидалення |
| `--version` | `bool` | `false` | Виводить `novus-installer <version>` (із хешем коміту та датою збірки у релізних версіях) і завершує роботу |

## Змінні середовища часу виконання

Нижче наведено точні змінні середовища, які зчитуються через `os.Getenv` у `novus-installer`:

| Змінна | Статус | За замовчуванням | Призначення |
| --- | --- | --- | --- |
| `NOVUS_INSTALLER_PANEL_RELEASE_URL` | Активна | `https://github.com/SGC-NOVUS/panel/releases/latest/download/novus-panel-go-linux-{amd64,arm64}.tar.gz` | Перевизначає URL архіву релізу Panel Go |
| `NOVUS_INSTALLER_AGENT_BINARY_URL` | Активна | `https://github.com/SGC-NOVUS/agent/releases/latest/download/novus-agent-linux-{amd64,arm64}` | Перевизначає URL завантаження бінарного файлу Agent |
| `NOVUS_INSTALLER_GITHUB_PAT` | Активна | *(порожньо)* | Резервний GitHub PAT; надсилається як `Authorization: token ...` **лише** якщо `panelReleaseURL` містить `api.github.com` |
| `NOVUS_INSTALLER_MODULE_REGISTRY_URL` | Активна | `https://raw.githubusercontent.com/SGC-NOVUS/modules/main/registry/index.json` | Записується як `MODULE_REGISTRY_URL` до `/etc/novus/secrets/novus-panel.env` (резервна змінна: `MODULE_REGISTRY_URL`) |
| `NOVUS_INSTALLER_MODULE_BOOTSTRAP_POOL` | **Мертвий код** | — | Зчитується лише у невикористовуваній функції `resolveInstallerModuleBootstrapPool()` (резервна змінна: `MODULE_REGISTRY_ALLOWED_MODULES`); не має ефекту |

### Примітка щодо `NOVUS_AGENT_RESOURCE_PROFILE`

`NOVUS_AGENT_RESOURCE_PROFILE` **не** зчитується із середовища процесу інсталятора. Крок 14 завжди записує `NOVUS_AGENT_RESOURCE_PROFILE="standard"` до `/etc/novus/novus-agent.env`, який обробляється файлом `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf`:

| Профіль | `MemoryMax` | `CPUQuota` | `TasksMax` |
| --- | --- | --- | --- |
| `tiny` | `128M` | `20%` | `1024` |
| `standard` *(за замовчуванням)* | `256M` | `40%` | `2048` |
| `performance` | `512M` | `80%` | `4096` |

Щоб змінити профіль після встановлення:

```bash
sudo sed -i 's/^NOVUS_AGENT_RESOURCE_PROFILE=.*/NOVUS_AGENT_RESOURCE_PROFILE="performance"/' /etc/novus/novus-agent.env
sudo systemctl daemon-reload
sudo systemctl restart novus-agent
```

## Матриця портів і правил UFW

| Порт / Протокол | Сервіс | Прив'язка | Перевіряється у preflight | Додається правило UFW |
| --- | --- | --- | --- | --- |
| `22/tcp` | OpenSSH | хост | Ні | `ALLOW` |
| `80/tcp` | Nginx HTTP / ACME | `0.0.0.0:80` | **Так** | `ALLOW` |
| `443/tcp` | Nginx HTTPS | `0.0.0.0:443` | **Так** | `ALLOW` |
| `8080/tcp` | Вебінтерфейс інсталятора *(тимчасовий)* | `--listen` (`:8080`) | Ні | Не відкривається |
| `8080/tcp` | `novus-agent` HTTP/WS/проби | `127.0.0.1:8080` | Ні | Лише localhost |
| `9443/tcp` | `novus-agent` gRPC mTLS | `127.0.0.1:9443` | Ні | `ALLOW` |
| `18086/tcp` | `novus-id` OIDC HTTP | `127.0.0.1:18086` | Ні | Лише localhost |
| `18087/tcp` | `novus-panel` Control-Plane HTTP | `127.0.0.1:18087` | Ні | Лише localhost |
| `5432/tcp` | PostgreSQL 18 | Unix-сокет / `5432` | Ні | Лише localhost (локальний режим) |

## Карта файлової системи на цільовому хості

| Шлях | Права / Власник | Опис |
| --- | --- | --- |
| `/usr/local/bin/novus-panel` | `0755 root:root` | Бінарний файл Control-Plane (вбудовані SPA/PWA) |
| `/usr/local/bin/novus-id` | `0755 root:root` | Автономний бінарний файл OIDC IdP (вбудована SPA) |
| `/usr/local/bin/novus-agent` | `0755 root:root` | Бінарний файл демона хост-агента |
| `/opt/novus-deploy/{deploy,database}` | `0755` | Скрипти міграцій і SQL-файли PostgreSQL |
| `/var/lib/novus-panel/` | `0700 novus:novus` | `StateDirectory` / `WorkingDirectory` для панелі |
| `/var/lib/novus/volumes/{games,service,web}` | `0755` | Канонічні постійні томи екземплярів |
| `/www/sites/` | `0755` | Класичні вебсайти на рівні хоста |
| `/etc/novus/manifest.json` | `0600` | Маніфест початкового завантаження (`schema_version: "1.1"`) |
| `/etc/novus/installer-audit.log` | `0600` | Журнал аудиту інсталятора у форматі JSON Lines (без ротації) |
| `/etc/novus/agent.yaml` | `0600` | Стан сполучення агента, зашифрований AES-256-GCM |
| `/etc/novus/novus-agent.env` | `0600` | Змінні середовища часу виконання агента |
| `/etc/novus/secrets/` | `0750 root:novus` | Каталог секретів Control-Plane та IdP |
| `/etc/novus/secrets/novus-panel.env` | `0640 root:novus` | Середовище панелі |
| `/etc/novus/secrets/novus-id.env` | `0640 root:novus_id` | Середовище IdP |
| `/etc/novus/secrets/master.sealed` | `0640 root:novus` | Запечатаний майстер-ключ із прив'язкою до обладнання |
| `/etc/novus/secrets/master.sealed.next` | `0600` | Порожня заглушка для майбутньої ротації |
| `/etc/novus/secrets/module_registry_public_keys.json` | `0640 root:novus` | Вбудований ключ перевірки Ed25519/RSA (`sgc-novus-modules`) |
| `/etc/novus/panel-go/node.kek` | `0600 novus:novus` | 32-байтний ключ KEK облікових даних вузла у base64 |
| `/etc/novus/id-go/active.pem` | `0600 novus_id:novus_id` | Ключ підпису OIDC RSA-2048 PKCS#8 |
| `/etc/novus/tls/` | `0755` / ключі `0600` | Внутрішній ЦС ECDSA P-256, сертифікат/ключ агента та клієнта панелі |
| `/etc/novus/ssl/<domain>.{crt,key}` | `0600` | Користувацькі файли TLS (лише для SSL-режиму `custom`) |
| `/root/.secrets/certbot/cloudflare.ini` | `0600` | API-токен Cloudflare DNS (лише для SSL-режиму `cloudflare`) |
| `/etc/nginx/sites-available/novus-installer.conf` | `0644` | Згенерована конфігурація віртуального хоста Nginx (символічне посилання в `sites-enabled/`) |
| `/etc/apt/sources.list.d/pgdg.list` | `0644` | APT-джерело PostgreSQL PGDG |
| `/etc/systemd/system/novus-{id,panel,agent}.service` | `0644` | Згенеровані unit-файли systemd |
| `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf` | `0644` | Drop-in файл квот ресурсів для `novus-agent` |

## Системні користувачі та юніти Systemd

- **`novus`** (`--system --no-create-home --shell /usr/sbin/nologin`) — запускає `novus-panel.service` з параметрами `LoadCredential=master.sealed:/etc/novus/secrets/master.sealed` і `--production`.
- **`novus_id`** (`--system --no-create-home --shell /usr/sbin/nologin`) — запускає `novus-id.service` з `ExecStartPre=/usr/local/bin/novus-id --check`.
- **`root`** — запускає `novus-agent.service` (керує Docker, Nginx, UFW, Fail2Ban, systemd, томами VFS).
