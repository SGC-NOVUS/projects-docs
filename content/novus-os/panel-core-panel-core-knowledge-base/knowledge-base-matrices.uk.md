---
id: knowledge-base-matrices
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 20
status: active
version: 0.12.1-dev
title: Зведені матриці екосистеми
description: Єдина довідкова сторінка з матрицями сумісності версій, портів та UFW,
  структури файлової системи, юнітів systemd, користувачів, профілів ресурсів і команд
  CLI для всіх репозиторіїв NOVUS-OS.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/matrices.md
managed_by: sync_private_docs
---
# Зведені матриці екосистеми

## 1. Базова матриця сумісності

| Компонент | Репозиторій / Гілка | Версія | Інструментарій Go | Активна роль |
| --- | --- | --- | --- | --- |
| **`panel-core`** | `SGC-NOVUS/panel-core` (`GO`) | `0.12.1-dev` | `1.27` (`go.mod`) / `1.27.5` (CI) | Control-Plane (`novus-panel`, `novus-id`) |
| **`agent-core`** | `SGC-NOVUS/agent-core` (`GO`) | `v0.8.1-dev` | `1.26.0` (`go.mod`) / `1.27.5` (CI) | Data-Plane (`novus-agent`, `novus-grpc-probe`) |
| **`installer`** | `SGC-NOVUS/installer` (`main`) | `v0.2.4-dev` | `1.26.0` (`go.mod`) / `1.27.5` (CI) | Тимчасовий інсталятор (`novus-installer`) |
| **`modules`** | `SGC-NOVUS/modules` (`main`) | `1.0.0` (реєстр) | — | 20 маніфестів модулів, контрактів та реєстр |

## 2. Матриця портів і міжмережевого екрана

| Порт / Протокол | Процес | Типова прив'язка | Доступність | Примітки |
| --- | --- | --- | --- | --- |
| `22/tcp` | `sshd` | хост | Публічний / обмежений | SSH для адміністрування |
| `80/tcp` | `nginx` | `0.0.0.0:80` | Публічний | HTTP-перенаправлення + ACME HTTP-01 |
| `443/tcp` | `nginx` | `0.0.0.0:443` | Публічний | Зворотний проксі HTTPS TLS 1.2/1.3 |
| `2022/tcp` | `novus-agent` | `:2022` | Опціонально / обмежений | Слухач лише для SFTP (без shell/exec) |
| `5432/tcp` | `postgresql` | сокет / loopback | Локальний хост | БД Control-Plane (`novus_os`, `novus_id`, `novus_sd`) |
| `3306/tcp` | `mariadb` *(опціонально)* | localhost | Локальний хост | Клієнтські бази даних (`PAYLOAD_DB_*`) |
| `8080/tcp` | `novus-installer` *(тимчасово)* | `--listen` (`:8080`) | **Використовуйте SSH-тунель** | Не відкривається в UFW; самовидаляється після завершення |
| `8080/tcp` | `novus-agent` | `127.0.0.1:8080` | Лише loopback | `/api/v1/health`, WS-консоль, підписані перевірки |
| `9443/tcp` | `novus-agent` | `127.0.0.1:9443` / `:9443` | Довірені IP панелі | gRPC TLS 1.3 / mTLS (правило UFW `ALLOW` додає інсталятор) |
| `18086/tcp` | `novus-id` | `127.0.0.1:18086` | Обов'язково loopback | За Nginx `id.domain.com` (`/health` → `404`) |
| `18087/tcp` | `novus-panel` | `127.0.0.1:18087` (інсталятор) / `:18080` (шаблон) / `:8081` (dev) | Лише loopback | За Nginx `panel.domain.com` |

## 3. Канонічна матриця файлової системи та власників

| Шлях | Права / Власник | Компонент | Вміст |
| --- | --- | --- | --- |
| `/usr/local/bin/novus-{panel,id,agent}` | `0755 root:root` | Усі | Виконувані файли середовища виконання Go |
| `/opt/novus-deploy/{deploy,database}` | `0755` | `panel-core` | Скрипт міграції та файли SQL |
| `/var/lib/novus-panel/` | `0700 novus:novus` | `novus-panel` | `WorkingDirectory` / `StateDirectory` |
| `/var/lib/novus/volumes/{games,service,web}` | `0755` | `novus-agent` | Постійні томи екземплярів |
| `/www/containers` | символічне посилання → `volumes/web` | `novus-agent` | Лише псевдонім для навігації |
| `/www/sites/` | `0755` | `novus-agent` | Класичні вебсайти рівня хоста |
| `/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS` | керований | `novus-agent` | Локальне хмарне сховище резервних копій VFS |
| `/etc/novus/secrets/` | `0750 root:novus` | Control-Plane | Каталог секретів (поза коренем вебсервера) |
| `/etc/novus/secrets/novus-panel.env` | `0640 root:novus` | `novus-panel` | Змінні середовища панелі |
| `/etc/novus/secrets/novus-id.env` | `0640 root:novus_id` | `novus-id` | Змінні середовища IdP |
| `/etc/novus/secrets/master.sealed` | `0640 root:novus` | `novus-panel` | Запечатаний 32-байтовий майстер-ключ (`NOVUS_HYBRID_AUTO_UNSEAL_V1`) |
| `/etc/novus/secrets/module_registry_public_keys.json` | `0640 root:novus` | `novus-panel` | Ключі перевірки підписів модулів |
| `/etc/novus/panel-go/node.kek` | `0600 novus:novus` | `novus-panel` | KEK облікових даних вузлів |
| `/etc/novus/id-go/active.pem` | `0600 novus_id:novus_id` | `novus-id` | Ключ підпису OIDC RSA-2048 |
| `/etc/novus/tls/` | ключі `0600` | Panel + Agent | Внутрішній CA ECDSA P-256 + кінцеві сертифікати |
| `/etc/novus/agent.yaml` | `0600` | `novus-agent` | Зашифрований стан сполучення |
| `/etc/novus/novus-agent.env` | `0600` | `novus-agent` | Змінні середовища агента |
| `/etc/novus/manifest.json` | `0600` | `installer` | Маніфест початкового налаштування (`schema_version: 1.1`) |
| `/etc/novus/installer-audit.log` | `0600` | `installer` | Журнал встановлення у форматі JSON-lines (без ротації) |
| `/run/novus/agent.sock` | `0660 root:novus-panel` | `novus-agent` | Unix IPC (`agent.ping`, `ping`, `status`) |

## 4. Юніти Systemd і профілі ресурсів

| Юніт | Користувач | Тип | Спеціальні директиви |
| --- | --- | --- | --- |
| `novus-panel.service` | `novus` | `simple` | `LoadCredential=master.sealed:...`, `ProtectSystem=strict`, `NoNewPrivileges`, `ExecStart=/usr/local/bin/novus-panel --production` |
| `novus-id.service` | `novus_id` | `simple` | `ExecStartPre=/usr/local/bin/novus-id --check`, порожній `CapabilityBoundingSet` |
| `novus-agent.service` | `root` | `notify` | `WatchdogSec=30`, `LimitNOFILE=1048576`, `ExecStart=/usr/local/bin/novus-agent daemon` |

Профілі drop-in systemd для `novus-agent` (`20-resource-profile.conf`):

| Профіль | `MemoryMax` | `CPUQuota` | `TasksMax` |
| --- | --- | --- | --- |
| `tiny` | `128M` | `20%` | `1024` |
| `standard` *(типовий)* | `256M` | `40%` | `2048` |
| `performance` | `512M` | `80%` | `4096` |

## 5. Коротка матриця CLI

| Бінарний файл | Основні підкоманди / прапорці |
| --- | --- |
| `novus-installer` | `--listen`, `--dev`, `--dry-run`, `--version` |
| `novus-agent` | `daemon` (типово), `generate-pairing-token --ttl-minutes`, `pairing-status`, `version` |
| `novus-grpc-probe` | `-endpoint`, `-panel-uuid`, `-master-secret`, `-node-uuid`, `-mode`, `-timeout`, `-insecure`, `-tls-*` |
| `novus-panel` | `--production`, `--check`, `--check-production-config`, `--version`, `bootstrap-passkey`, `audit-oim-cutover`, `audit-node-credentials`, `seal-node-grpc-secrets --apply`, `seal-node-legacy-keys --apply`, `restore-node-legacy-keys --apply`, `rotate-master-key`, `branding-seed`, `seed-ref-options` |
| `novus-id` | `--check`, `audit-legacy-cutover`, `import-panel-totp [--apply]`, `recover-panel-password <nid>`, `set-legacy-password <nid>`, `client-register <id> <uri>`, `client-rotate <id> <uri>` |
