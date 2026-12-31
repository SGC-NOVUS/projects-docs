---
id: panel-core-data-protection
cluster: novus-os
category: panel-core-panel-core-security
order: 20
status: active
version: 0.12.1-dev
title: 'Защита идентификационных данных и информации'
description: 'Как NOVUS-OS защищает учётные данные, записи идентификации, секреты узлов, токены OAuth2 и резервные копии в среде выполнения Go (PostgreSQL 18).'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/security/db_id_data_protection.md
managed_by: sync_private_docs
---
# Защита идентификационных данных и информации

Это руководство описывает, как данные изолируются, шифруются и запрашиваются в `novus-panel`, `novus-id` и PostgreSQL 18 (заменяет прежнюю документацию, ориентированную на PHP-сервис).

## Классификация и изоляция данных

| Контур / База данных | Содержимое | Шифрование и контроль доступа |
| --- | --- | --- |
| **`novus_id`** | Учётные записи (`NID-*`), хеши паролей bcrypt, секреты TOTP, учётные данные Passkey, клиенты OAuth2, токены, сеансы | Роль `novus_id` с минимальными привилегиями; доступ к `oauth_clients` только на `SELECT` через RPC-функции `SECURITY DEFINER` (`0082`); подпись токенов RSA-2048 RS256 (`active.pem`) с ротацией устаревших ключей JWKS |
| **`novus_os`** | Узлы, запечатанные учётные данные gRPC, настройки (`panel_settings`), экземпляры, резервные копии, политики OIM/IAM | Учётные данные узлов запечатываются с помощью `node.kek`; мастер-ключ Control-Plane запечатывается с помощью `master.sealed` (`NOVUS_HYBRID_AUTO_UNSEAL_V1`, AES-256-GCM) |
| **`novus_sd`** | Инциденты IMS и архивные тикеты | Изолированная база данных; устаревшие записи автоматически архивируются воркером `sd_archiver` (`NOVUS_SD_ARCHIVE_MONTHS`) |
| **Клиентская MariaDB (`PAYLOAD_DB_*`, необязательно)** | Пользовательские базы данных веб-сайтов и приложений | Строго отделена от баз данных Control-Plane; межбазовые SQL-объединения (`JOIN`) отсутствуют |
| **Тома хоста** | `/var/lib/novus/volumes/{games,service,web}` | Изолируются через `novus-agent` (`scoped_runtime` + проверки выхода по символическим ссылкам); секреты хоста в контейнеры не монтируются |

## Практики управления ключами

- **Хранение паролей:** хеширование `bcrypt` со сравнением за константное время и фиктивной проверкой хеша для несуществующих пользователей.
- **Защита сеансов и тикетов:** cookie `__Host-novus-session` (`HttpOnly`, `Secure`), одноразовые тикеты `NOVUS_PTY_TICKET_SECRET` и ограниченные областью действия API-ключи Bearer.
- **Ротация ключей подписи (`novus-id`):** храните предыдущие открытые ключи RSA в `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS` при ротации `active.pem`, чтобы ранее выданные JWT корректно проверялись в течение льготного периода.
- **Ротация мастер-ключа (`novus-panel`):** используйте `novus-panel rotate-master-key` при наличии проверенных резервных копий на внешнем хосте.
- **Ротация учётных данных узлов:** проводите аудит с помощью `novus-panel audit-node-credentials` и повторно запечатывайте секреты командой `novus-panel seal-node-grpc-secrets --apply`.
- **Минимизация журналов:** Nginx отключает журналы доступа и ошибок для обратных вызовов SSO и потоков `/ws/instances/`; никогда не записывайте в журналы токены Bearer, секреты клиентов или ключи TOTP.
