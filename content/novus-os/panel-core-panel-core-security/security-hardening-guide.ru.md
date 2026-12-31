---
id: panel-core-hardening-guide
cluster: novus-os
category: panel-core-panel-core-security
order: 10
status: active
version: 0.12.1-dev
title: "Руководство по усилению защиты"
description: "Чек-лист по усилению защиты в продакшене для novus-panel, novus-id, PostgreSQL 18, Nginx, systemd, MFA/SSO и резервных копий секретов."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/security/hardening_guide.md
managed_by: sync_private_docs
---
# Руководство по усилению защиты

Выполняйте этот чек-лист при каждом продакшен-развёртывании **NOVUS-OS**.

## 1. Управление идентификацией и доступом

- **Немедленно подключите Passkeys и TOTP** для `NID-0000000` (`global_admin`) и сохраните коды восстановления в офлайн-хранилище.
- **Отделяйте повседневные операции от `system_admin`:** назначайте роли `viewer`, `operator`, `server_admin` или `db_manager` для рутинных задач; защитите `system_admin` аппаратными Passkeys WebAuthn.
- **Принудительно включайте SSO там, где это уместно:** настройте внешний OIDC в разделе **Настройки → Аутентификация** (**Settings → Authentication**, `enforce_panel_login`) или задайте `NOVUS_SSO_ONLY=true`; сохраняйте проверенную аварийную процедуру входа (break-glass) через `?local=1`.
- **Ограничивайте собственные приложения OAuth2:** периодически проверяйте приложения, созданные пользователями (`is_trusted = false`, не более 10 на пользователя), если открыта самостоятельная регистрация (`NOVUS_ID_REGISTRATION_ENABLED`).

## 2. Защита сети и периметра

- Держите `novus-panel` (`127.0.0.1:18087` / `:18080`) и `novus-id` (`127.0.0.1:18086`, loopback обязателен) за Nginx с TLS 1.2/1.3.
- Убедитесь, что Nginx применяет ограничение частоты запросов (`12r/m` на вход/SSO/Passkey/восстановление/TOTP, `120r/m` на `/oauth/token` и `/oauth/revoke`), отключает журналы access/error для SSO и `/ws/instances/`, добавляет заголовок `X-Robots-Tag: noindex, nofollow` на `id.domain.com` и возвращает `404` при внешнем обращении к `https://id.domain.com/health`.
- Ограничьте доступ к TCP `9443` (Agent gRPC) правилами межсетевого экрана только для доверенных исходящих IP-адресов `novus-panel` на удалённых узлах; включите `NOVUS_AGENT_GRPC_CLIENT_CA` (mTLS) на каждом привязанном узле.
- Держите HTTP-слушатель `novus-agent` привязанным строго к `127.0.0.1:8080`.

## 3. Секреты и изоляция systemd

- Никогда не размещайте файлы `.env` внутри веб-корней или монтируемых томов контейнеров; сохраняйте `NOVUS_PANEL_ENV_FILE=/dev/null` в systemd.
- Проверьте ограничительные права доступа:
  - `/etc/novus/secrets/` (`0750 root:novus`)
  - `/etc/novus/secrets/novus-panel.env` (`0640 root:novus`)
  - `/etc/novus/secrets/novus-id.env` (`0640 root:novus_id`)
  - `/etc/novus/panel-go/node.kek` (`0600 novus:novus`)
  - `/etc/novus/id-go/active.pem` (`0600 novus_id:novus_id`)
  - `/etc/novus/agent.yaml` и `/etc/novus/novus-agent.env` (`0600`)
- Убедитесь, что `novus-panel.service` использует `ProtectSystem=strict`, `NoNewPrivileges` и `LoadCredential=master.sealed:...`, а `novus-id.service` сохраняет пустой `CapabilityBoundingSet`.

## 4. Принцип наименьших привилегий для баз данных

- Держите базы данных `novus_os`, `novus_id` и `novus_sd` изолированными в PostgreSQL 18 с ролями `NOSUPERUSER NOCREATEDB NOCREATEROLE`.
- Никогда не выдавайте прямые права `INSERT`/`UPDATE`/`DELETE` на таблицу `oauth_clients` роли времени выполнения `novus_id` — используйте функции `SECURITY DEFINER`, добавленные в миграции `0082`.
- Держите необязательные клиентские базы данных (`PAYLOAD_DB_*` MariaDB) полностью отделёнными от баз данных плоскости управления (Control-Plane).

## 5. Защитные механизмы на уровне приложения

- Встроенные глобальные заголовки безопасности, защищённый от SSRF исходящий HTTP-клиент, экранирование SQL `LIKE`, защита от атак по времени через фиктивный хеш (dummy-hash) при входе и ограничение частоты запросов по маршрутам включены по умолчанию в Go (`2efa192`).
- Включите `NOVUS_LICENSE_ENFORCEMENT=on` при развёртывании лицензируемых коммерческих окружений.
- Регулярно планируйте **Restore Drill** (учения по восстановлению) и внешнее зашифрованное резервное копирование `master.sealed`, `node.kek`, `active.pem`, внутреннего центра сертификации mTLS и `agent.yaml`.
