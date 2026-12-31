---
id: panel-core-hardening-guide
cluster: novus-os
category: panel-core-panel-core-security
order: 10
status: active
version: 0.12.1-dev
title: "Посібник із посилення захисту"
description: "Чеклист із посилення захисту в продакшені для novus-panel, novus-id, PostgreSQL 18, Nginx, systemd, MFA/SSO та резервних копій секретів."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/security/hardening_guide.md
managed_by: sync_private_docs
---
# Посібник із посилення захисту

Виконуйте цей чеклист для кожного продакшен-розгортання **NOVUS-OS**.

## 1. Керування ідентифікацією та доступом

- **Негайно підключіть Passkeys і TOTP** для `NID-0000000` (`global_admin`) і збережіть коди відновлення в офлайн-сховищі.
- **Відокремлюйте повсякденні операції від `system_admin`:** призначайте ролі `viewer`, `operator`, `server_admin` або `db_manager` для рутинних завдань; захищайте `system_admin` апаратними Passkeys WebAuthn.
- **Примусово вмикайте SSO там, де це доречно:** налаштуйте зовнішній OIDC у розділі **Налаштування → Автентифікація** (**Settings → Authentication**, `enforce_panel_login`) або задайте `NOVUS_SSO_ONLY=true`; підтримуйте перевірену аварійну процедуру входу (break-glass) через `?local=1`.
- **Обмежуйте власні застосунки OAuth2:** періодично перевіряйте створені користувачами застосунки (`is_trusted = false`, щонайбільше 10 на користувача), якщо відкрито самостійну реєстрацію (`NOVUS_ID_REGISTRATION_ENABLED`).

## 2. Захист мережі та периметра

- Тримайте `novus-panel` (`127.0.0.1:18087` / `:18080`) та `novus-id` (`127.0.0.1:18086`, loopback обов'язковий) за Nginx із TLS 1.2/1.3.
- Переконайтеся, що Nginx застосовує обмеження частоти запитів (`12r/m` на вхід/SSO/Passkey/відновлення/TOTP, `120r/m` на `/oauth/token` і `/oauth/revoke`), вимикає журнали access/error для SSO та `/ws/instances/`, встановлює заголовок `X-Robots-Tag: noindex, nofollow` на `id.domain.com` і повертає `404` при зовнішньому зверненні до `https://id.domain.com/health`.
- Обмежте доступ до TCP `9443` (Agent gRPC) правилами міжмережевого екрана лише для довірених вихідних IP-адрес `novus-panel` на віддалених вузлах; увімкніть `NOVUS_AGENT_GRPC_CLIENT_CA` (mTLS) на кожному прив'язаному вузлі.
- Тримайте HTTP-слухач `novus-agent` прив'язаним суворо до `127.0.0.1:8080`.

## 3. Секрети та ізоляція systemd

- Ніколи не розміщуйте файли `.env` усередині вебкоренів або монтованих томів контейнерів; зберігайте `NOVUS_PANEL_ENV_FILE=/dev/null` у systemd.
- Перевірте обмежувальні права доступу:
  - `/etc/novus/secrets/` (`0750 root:novus`)
  - `/etc/novus/secrets/novus-panel.env` (`0640 root:novus`)
  - `/etc/novus/secrets/novus-id.env` (`0640 root:novus_id`)
  - `/etc/novus/panel-go/node.kek` (`0600 novus:novus`)
  - `/etc/novus/id-go/active.pem` (`0600 novus_id:novus_id`)
  - `/etc/novus/agent.yaml` та `/etc/novus/novus-agent.env` (`0600`)
- Переконайтеся, що `novus-panel.service` використовує `ProtectSystem=strict`, `NoNewPrivileges` і `LoadCredential=master.sealed:...`, а `novus-id.service` зберігає порожній `CapabilityBoundingSet`.

## 4. Принцип найменших привілеїв для баз даних

- Тримайте бази даних `novus_os`, `novus_id` і `novus_sd` ізольованими в PostgreSQL 18 з ролями `NOSUPERUSER NOCREATEDB NOCREATEROLE`.
- Ніколи не надавайте прямих прав `INSERT`/`UPDATE`/`DELETE` на таблицю `oauth_clients` ролі часу виконання `novus_id` — покладайтеся на функції `SECURITY DEFINER`, додані в міграції `0082`.
- Тримайте необов'язкові клієнтські бази даних (`PAYLOAD_DB_*` MariaDB) повністю відокремленими від баз даних площини керування (Control-Plane).

## 5. Захисні механізми на рівні застосунку

- Вбудовані глобальні заголовки безпеки, захищений від SSRF вихідний HTTP-клієнт, екранування SQL `LIKE`, захист від атак за часом через фіктивний хеш (dummy-hash) під час входу та обмеження частоти запитів за маршрутами увімкнені за замовчуванням у Go (`2efa192`).
- Увімкніть `NOVUS_LICENSE_ENFORCEMENT=on` під час розгортання ліцензованих комерційних середовищ.
- Регулярно плануйте **Restore Drill** (навчання з відновлення) та зовнішнє зашифроване резервне копіювання `master.sealed`, `node.kek`, `active.pem`, внутрішнього центру сертифікації mTLS і `agent.yaml`.
