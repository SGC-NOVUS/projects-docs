---
id: knowledge-base-matrices
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 20
status: active
version: 0.12.1-dev
title: Сводные матрицы экосистемы
description: Единая справочная страница с матрицами совместимости версий, портов и
  UFW, структуры файловой системы, модулей systemd, пользователей, профилей ресурсов
  и команд CLI для всех репозиториев NOVUS-OS.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/matrices.md
managed_by: sync_private_docs
---
# Сводные матрицы экосистемы

## 1. Базовая матрица совместимости

| Компонент | Репозиторий / Ветка | Версия | Инструментарий Go | Активная роль |
| --- | --- | --- | --- | --- |
| **`panel-core`** | `SGC-NOVUS/panel-core` (`GO`) | `0.12.1-dev` | `1.27` (`go.mod`) / `1.27.5` (CI) | Control-Plane (`novus-panel`, `novus-id`) |
| **`agent-core`** | `SGC-NOVUS/agent-core` (`GO`) | `v0.8.1-dev` | `1.26.0` (`go.mod`) / `1.27.5` (CI) | Data-Plane (`novus-agent`, `novus-grpc-probe`) |
| **`installer`** | `SGC-NOVUS/installer` (`main`) | `v0.2.4-dev` | `1.26.0` (`go.mod`) / `1.27.5` (CI) | Временный установщик (`novus-installer`) |
| **`modules`** | `SGC-NOVUS/modules` (`main`) | `1.0.0` (реестр) | — | 20 манифестов модулей, контрактов и реестр |

## 2. Матрица портов и межсетевого экрана

| Порт / Протокол | Процесс | Привязка по умолчанию | Доступность | Примечания |
| --- | --- | --- | --- | --- |
| `22/tcp` | `sshd` | хост | Публичный / ограниченный | SSH для администрирования |
| `80/tcp` | `nginx` | `0.0.0.0:80` | Публичный | HTTP-перенаправление + ACME HTTP-01 |
| `443/tcp` | `nginx` | `0.0.0.0:443` | Публичный | Обратный прокси HTTPS TLS 1.2/1.3 |
| `2022/tcp` | `novus-agent` | `:2022` | Опционально / ограниченный | Слушатель только для SFTP (без shell/exec) |
| `5432/tcp` | `postgresql` | сокет / loopback | Локальный хост | БД Control-Plane (`novus_os`, `novus_id`, `novus_sd`) |
| `3306/tcp` | `mariadb` *(опционально)* | localhost | Локальный хост | Клиентские базы данных (`PAYLOAD_DB_*`) |
| `8080/tcp` | `novus-installer` *(временно)* | `--listen` (`:8080`) | **Используйте SSH-туннель** | Не открывается в UFW; самоуничтожается после завершения |
| `8080/tcp` | `novus-agent` | `127.0.0.1:8080` | Только loopback | `/api/v1/health`, WS-консоль, подписанные проверки |
| `9443/tcp` | `novus-agent` | `127.0.0.1:9443` / `:9443` | Доверенные IP панели | gRPC TLS 1.3 / mTLS (правило UFW `ALLOW` добавляет установщик) |
| `18086/tcp` | `novus-id` | `127.0.0.1:18086` | Обязательно loopback | За Nginx `id.domain.com` (`/health` → `404`) |
| `18087/tcp` | `novus-panel` | `127.0.0.1:18087` (установщик) / `:18080` (шаблон) / `:8081` (dev) | Только loopback | За Nginx `panel.domain.com` |

## 3. Каноническая матрица файловой системы и владельцев

| Путь | Права / Владелец | Компонент | Содержимое |
| --- | --- | --- | --- |
| `/usr/local/bin/novus-{panel,id,agent}` | `0755 root:root` | Все | Исполняемые файлы среды выполнения Go |
| `/opt/novus-deploy/{deploy,database}` | `0755` | `panel-core` | Скрипт миграции и файлы SQL |
| `/var/lib/novus-panel/` | `0700 novus:novus` | `novus-panel` | `WorkingDirectory` / `StateDirectory` |
| `/var/lib/novus/volumes/{games,service,web}` | `0755` | `novus-agent` | Постоянные тома экземпляров |
| `/www/containers` | символическая ссылка → `volumes/web` | `novus-agent` | Только псевдоним для навигации |
| `/www/sites/` | `0755` | `novus-agent` | Классические веб-сайты уровня хоста |
| `/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS` | управляемый | `novus-agent` | Локальное облачное хранилище резервных копий VFS |
| `/etc/novus/secrets/` | `0750 root:novus` | Control-Plane | Каталог секретов (вне корня веб-сервера) |
| `/etc/novus/secrets/novus-panel.env` | `0640 root:novus` | `novus-panel` | Переменные окружения панели |
| `/etc/novus/secrets/novus-id.env` | `0640 root:novus_id` | `novus-id` | Переменные окружения IdP |
| `/etc/novus/secrets/master.sealed` | `0640 root:novus` | `novus-panel` | Запечатанный 32-байтовый мастер-ключ (`NOVUS_HYBRID_AUTO_UNSEAL_V1`) |
| `/etc/novus/secrets/module_registry_public_keys.json` | `0640 root:novus` | `novus-panel` | Ключи проверки подписей модулей |
| `/etc/novus/panel-go/node.kek` | `0600 novus:novus` | `novus-panel` | KEK учётных данных узлов |
| `/etc/novus/id-go/active.pem` | `0600 novus_id:novus_id` | `novus-id` | Ключ подписи OIDC RSA-2048 |
| `/etc/novus/tls/` | ключи `0600` | Panel + Agent | Внутренний CA ECDSA P-256 + конечные сертификаты |
| `/etc/novus/agent.yaml` | `0600` | `novus-agent` | Зашифрованное состояние сопряжения |
| `/etc/novus/novus-agent.env` | `0600` | `novus-agent` | Переменные окружения агента |
| `/etc/novus/manifest.json` | `0600` | `installer` | Манифест начальной настройки (`schema_version: 1.1`) |
| `/etc/novus/installer-audit.log` | `0600` | `installer` | Журнал установки в формате JSON-lines (без ротации) |
| `/run/novus/agent.sock` | `0660 root:novus-panel` | `novus-agent` | Unix IPC (`agent.ping`, `ping`, `status`) |

## 4. Юниты Systemd и профили ресурсов

| Юнит | Пользователь | Тип | Специальные директивы |
| --- | --- | --- | --- |
| `novus-panel.service` | `novus` | `simple` | `LoadCredential=master.sealed:...`, `ProtectSystem=strict`, `NoNewPrivileges`, `ExecStart=/usr/local/bin/novus-panel --production` |
| `novus-id.service` | `novus_id` | `simple` | `ExecStartPre=/usr/local/bin/novus-id --check`, пустой `CapabilityBoundingSet` |
| `novus-agent.service` | `root` | `notify` | `WatchdogSec=30`, `LimitNOFILE=1048576`, `ExecStart=/usr/local/bin/novus-agent daemon` |

Профили drop-in systemd для `novus-agent` (`20-resource-profile.conf`):

| Профиль | `MemoryMax` | `CPUQuota` | `TasksMax` |
| --- | --- | --- | --- |
| `tiny` | `128M` | `20%` | `1024` |
| `standard` *(по умолчанию)* | `256M` | `40%` | `2048` |
| `performance` | `512M` | `80%` | `4096` |

## 5. Краткая матрица CLI

| Бинарный файл | Основные подкоманды / флаги |
| --- | --- |
| `novus-installer` | `--listen`, `--dev`, `--dry-run`, `--version` |
| `novus-agent` | `daemon` (по умолчанию), `generate-pairing-token --ttl-minutes`, `pairing-status`, `version` |
| `novus-grpc-probe` | `-endpoint`, `-panel-uuid`, `-master-secret`, `-node-uuid`, `-mode`, `-timeout`, `-insecure`, `-tls-*` |
| `novus-panel` | `--production`, `--check`, `--check-production-config`, `--version`, `bootstrap-passkey`, `audit-oim-cutover`, `audit-node-credentials`, `seal-node-grpc-secrets --apply`, `seal-node-legacy-keys --apply`, `restore-node-legacy-keys --apply`, `rotate-master-key`, `branding-seed`, `seed-ref-options` |
| `novus-id` | `--check`, `audit-legacy-cutover`, `import-panel-totp [--apply]`, `recover-panel-password <nid>`, `set-legacy-password <nid>`, `client-register <id> <uri>`, `client-rotate <id> <uri>` |
