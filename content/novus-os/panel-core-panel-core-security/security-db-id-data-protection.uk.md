---
id: panel-core-data-protection
cluster: novus-os
category: panel-core-panel-core-security
order: 20
status: active
version: 0.12.1-dev
title: 'Захист ідентифікаційних даних та інформації'
description: 'Як NOVUS-OS захищає облікові дані, записи ідентифікації, секрети вузлів, токени OAuth2 та резервні копії в середовищі виконання Go (PostgreSQL 18).'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/security/db_id_data_protection.md
managed_by: sync_private_docs
---
# Захист ідентифікаційних даних та інформації

Цей посібник описує, як дані ізолюються, шифруються та запитуються в `novus-panel`, `novus-id` і PostgreSQL 18 (замінює попередні посилання на PHP-сервіс).

## Класифікація та ізоляція даних

| Контур / База даних | Вміст | Шифрування та контроль доступу |
| --- | --- | --- |
| **`novus_id`** | Облікові записи (`NID-*`), хеші паролів bcrypt, секрети TOTP, облікові дані Passkey, клієнти OAuth2, токени, сеанси | Роль `novus_id` із мінімальними привілеями; доступ до `oauth_clients` лише на `SELECT` через RPC-функції `SECURITY DEFINER` (`0082`); підпис токенів RSA-2048 RS256 (`active.pem`) із ротацією застарілих ключів JWKS |
| **`novus_os`** | Вузли, запечатані облікові дані gRPC, налаштування (`panel_settings`), екземпляри, резервні копії, політики OIM/IAM | Облікові дані вузлів запечатуються за допомогою `node.kek`; майстер-ключ Control-Plane запечатується за допомогою `master.sealed` (`NOVUS_HYBRID_AUTO_UNSEAL_V1`, AES-256-GCM) |
| **`novus_sd`** | Інциденти IMS і архівні тикети | Ізольована база даних; застарілі записи автоматично архівуються воркером `sd_archiver` (`NOVUS_SD_ARCHIVE_MONTHS`) |
| **Клієнтська MariaDB (`PAYLOAD_DB_*`, необов’язково)** | Користувацькі бази даних вебсайтів і застосунків | Суворо відокремлена від баз даних Control-Plane; міжбазові SQL-об’єднання (`JOIN`) відсутні |
| **Томи хоста** | `/var/lib/novus/volumes/{games,service,web}` | Ізолюються через `novus-agent` (`scoped_runtime` + перевірки виходу за символічними посиланнями); секрети хоста до контейнерів не монтуються |

## Практики керування ключами

- **Зберігання паролів:** хешування `bcrypt` із порівнянням за сталий час та фіктивною перевіркою хеша для неіснуючих користувачів.
- **Захист сеансів і тикетів:** cookie `__Host-novus-session` (`HttpOnly`, `Secure`), одноразові тикети `NOVUS_PTY_TICKET_SECRET` та обмежені областю дії API-ключі Bearer.
- **Ротація ключів підпису (`novus-id`):** зберігайте попередні відкриті ключі RSA в `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS` під час ротації `active.pem`, щоб видані JWT коректно перевірялися протягом пільгового періоду.
- **Ротація майстер-ключа (`novus-panel`):** використовуйте `novus-panel rotate-master-key` за наявності перевірених резервних копій на зовнішньому хості.
- **Ротація облікових даних вузлів:** проводьте аудит через `novus-panel audit-node-credentials` і повторно запечатуйте секрети командою `novus-panel seal-node-grpc-secrets --apply`.
- **Мінімізація журналів:** Nginx вимикає журнали доступу та помилок для зворотних викликів SSO і потоків `/ws/instances/`; ніколи не записуйте в журнали токени Bearer, секрети клієнтів або ключі TOTP.
