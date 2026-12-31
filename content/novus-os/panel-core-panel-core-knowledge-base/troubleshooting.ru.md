---
id: panel-core-troubleshooting
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 30
status: active
version: 0.12.1-dev
title: Устранение неполадок и полный реестр кодов ошибок
description: 'Исчерпывающие сценарии диагностики по симптомам и реальный каталог JSON-кодов ошибок Go, охватывающий все 22 Go-домена panel-core, novus-id, novus-agent, novus-installer и PostgreSQL 18.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/TROUBLESHOOTING.md
managed_by: sync_private_docs
---
# Устранение неполадок и полный реестр кодов ошибок

В этом реестре собраны **реальные JSON-коды ошибок**, которые напрямую возвращают `panel-core/core-go/internal/`, `novus-id`, `agent-core` и `novus-installer`, вместе с первопричинами и точными командами восстановления.

---

## 1. Команды первичной диагностики

```bash
# 1. Service state
sudo systemctl status novus-panel novus-id novus-agent nginx postgresql --no-pager

# 2. Local health endpoints (use loopback; id.domain.com/health intentionally returns 404 via Nginx)
curl -sfS -H "Host: panel.domain.com" http://127.0.0.1:18087/api/health
curl -sfS http://127.0.0.1:18086/health
curl -sfS http://127.0.0.1:8080/api/v1/health

# 3. Validate configs without starting listeners
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) /usr/local/bin/novus-panel --check
sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) /usr/local/bin/novus-id --check
sudo nginx -t

# 4. Recent structured logs (includes background_worker_* events)
sudo journalctl -u novus-panel -u novus-id -u novus-agent -n 150 --no-pager

# 5. NTP clock skew (HMAC window default ±15s)
timedatectl status

# 6. Probe gRPC TLS / mTLS / HMAC signing directly
novus-grpc-probe -endpoint node1.domain.com:9443 -panel-uuid <PANEL_UUID> -master-secret <SECRET> -node-uuid <NODE_UUID> -mode health
```

---

## 2. Междоменные коды HTTP и аутентификации

| Код ошибки | HTTP | Значение и устранение |
| --- | :---: | --- |
| `invalid_json` | `400` | Тело запроса содержит некорректный JSON или нарушает строгий разбор полей (`DisallowUnknownFields`). |
| `method_not_allowed` | `405` | Неверный HTTP-метод для зарегистрированного маршрута Go mux. |
| `panel_token_required` / `invalid_panel_token` | `401` | Отсутствует, истекла или недействительна cookie `__Host-novus-session` либо API-ключ Bearer. Выполните повторный вход на `/login`. |
| `permission_denied` / `forbidden` | `403` | У аутентифицированного пользователя отсутствует необходимый ключ прав (проверьте назначения `0014`/`0029`/`0042`; обратите внимание, что `db_manager` и `platform.registry.*` изначально не имеют прямых выданных прав). |
| `step_up_required` | `423` | Для чувствительного действия требуется свежее подтверждение 6-значным TOTP-кодом. Пройдите модальное окно step-up (`POST /api/auth/mfa/verify`) и повторите запрос. |
| `identity_authorization_unavailable` / `panel_auth_unavailable` | `503` | БД или сервисная зависимость аутентификации/IAM недоступна; проверьте `postgresql.service` и DSN для `novus_id`. |
| `database_unavailable` | `503` | Не удалось подключиться к PostgreSQL 18; проверьте `systemctl status postgresql` и учетные данные DSN. |
| `not_found` | `404` | Маршрут или идентификатор целевого ресурса не существует (также возвращается для отложенных до v1.1 путей `bots`/`loader`/`matrices`). |

---

## 3. Полный каталог кодов ошибок Go-доменов

### `security` и аутентификация панели
| Код(ы) | Причина и решение |
| --- | --- |
| `api_key_browser_session_required` | Для создания и управления API-ключами требуется интерактивная сессия браузера (а не другой API-ключ). |
| `api_key_generate_failed` / `api_key_not_found` / `api_key_required` | Проверьте подключение к БД, убедитесь, что ID ключа существует и не отозван, либо передайте `Authorization: Bearer <KEY>`. |
| `auth_origin_denied` | Заголовок `Origin` запроса не соответствует разрешенному источнику панели. |
| `cloudflare_kms_deploy_failed` | Проверьте области действия API-токена Cloudflare и ID аккаунта в разделе «Настройки → Безопасность». |
| `invalid_credentials` / `invalid_totp_secret` / `mfa_type_required` | Проверьте логин/пароль (активна защита по времени с фиктивным хешем), формат секрета TOTP и `type: "totp"`. |
| `rate_limited` | Сработало ограничение частоты запросов/защита от перебора; дождитесь истечения окна или проверьте ограничения Nginx и модуля `settings` (security entrance). |
| `sso_unavailable` | Внешний провайдер OIDC недоступен или метаданные обнаружения некорректны. Используйте **`https://panel.domain.com/login?local=1`** для экстренного локального входа и выполните проверку через `/api/novusid/admin/external/probe`. |
| `identity_mfa_unavailable` | Попытка входа под `system_admin` без зарегистрированного WebAuthn Passkey. Зарегистрируйте его через `novus-panel bootstrap-passkey <NID>` или используйте `global_admin` для первичного ввода в эксплуатацию. |

### `novusid` (автономный провайдер OIDC и портал аккаунта)
| Код(ы) | Причина и решение |
| --- | --- |
| `oauth_app_limit_reached` | Пользователь достиг квоты в **`10`** собственных OAuth2-приложений (`0082`). Удалите неиспользуемые приложения в разделе «Портал аккаунта → OAuth-приложения». |
| `oauth_app_name_required` / `oauth_app_not_found` / `oauth_app_redirect_invalid` | Имя — не более `120` рун; redirect URI — не более `8`, **только HTTPS**, максимум `512` символов, без userinfo и `#fragment`. |
| `cannot_unlink_last_method` | Нельзя отвязать последний оставшийся способ входа (сначала добавьте пароль, Passkey или другого провайдера). |
| `password_too_short` | Пароль портала аккаунта должен иметь длину **`12–72` байт**. |
| `passkey_origin_mismatch` / `passkey_rpid_mismatch` | Убедитесь, что `NOVUS_ID_PASSKEY_ORIGIN` точно совпадает с `https://id.domain.com` (без завершающего слэша). |
| `passkey_challenge_invalid` / `passkey_credential_not_found` / `passkey_failed` / `passkey_unavailable` | Повторите регистрацию/вход; убедитесь, что браузер поддерживает WebAuthn по HTTPS. |
| `otp_invalid` / `otp_not_found` / `otp_not_verified` / `recovery_token_invalid` | OTP истек или введен с ошибкой; проверьте доставку через почтовый шлюз (`mail_delivery_failed` / `mail_gateway_not_configured`). |
| `registration_disabled` | `NOVUS_ID_REGISTRATION_ENABLED` имеет значение `false` (ожидаемо для закрытых установок). |
| `social_already_linked` / `social_callback_invalid` / `social_state_invalid` / `social_token_exchange_failed` | Проверьте учетные данные провайдера и redirect URI `https://id.domain.com/auth/social/callback`. |
| `telegram_credentials_missing` / `telegram_hmac_invalid` | Настройте `bot_token` (или `client_id` + `client_secret`) и проверьте точность системных часов. |
| `ownership_mfa_required` / `ownership_proof_required` / `step_up_required` | Пройдите проверку TOTP или кода восстановления перед сменой пароля или чувствительными изменениями. |
| `insufficient_scope` / `unauthorized_client` / `unsupported_grant_type` / `invalid_grant` | Проверьте `allowed_grant_types` клиента (`authorization_code`, `refresh_token`, `client_credentials`) и scope `account.manage`; помните, что коды авторизации истекают через **`2m`**. |

### `novusidadmin` (административный интерфейс панели для NOVUS•ID и внешнего SSO)
| Код(ы) | Причина и решение |
| --- | --- |
| `csrf_origin_mismatch` | Отправляйте изменяющие запросы с соответствующего источника панели (`https://panel.domain.com`). |
| `cannot_delete_system_client` | Предустановленные системные клиенты (`novus-panel`, `novus-life`) защищены от удаления. |
| `redirect_uris_limit_exceeded` / `invalid_redirect_uri` / `invalid_grant_type` / `invalid_scope` | Исправьте метаданные OAuth2-клиента (`ClientEditorModal.vue`). |
| `logo_ssrf_blocked` / `logo_too_large` / `logo_unsupported_mime` / `logo_svg_unsafe` / `logo_fetch_failed` | Загружайте безопасные файлы `png`/`jpeg`/`webp`/`svg+xml`/`x-icon` напрямую; удаленная загрузка по URL отклоняет приватные/loopback IP и небезопасную разметку SVG. |
| `sso_issuer_invalid` / `issuer_domain_required` / `external_sso_*` | Укажите корректный HTTPS URL издателя и запустите `/api/novusid/admin/external/probe`. |
| `mail_gateway_not_configured` / `smtp_config_incomplete` / `resend_api_key_invalid` / `mail_test_failed` | Заполните все поля SMTP (хост/порт/TLS/аутентификация) или укажите корректный ключ Resend и повторите тест. |

### `agents`, `instances`, `networkchannels`, `transport` и `terminal`
| Код(ы) | Причина и решение |
| --- | --- |
| `agent_contract_unavailable` | Агент недоступен, несовпадение mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`), расхождение времени HMAC `>15s` или отсутствует RPC. Запустите `novus-grpc-probe` и проверьте `timedatectl`. |
| `instance_transfer_assignment_conflict` | Конфликт параллельного переноса/назначения, защищенный функцией `SECURITY DEFINER` из миграции `0062`. Дождитесь завершения активного переноса или проверьте журналы. |
| `instance_resource_quota_exceeded` | Уменьшите запрашиваемые CPU/RAM/диск/swap или увеличьте квоту узла (`SettingsNodesTab.vue`). |
| `instance_node_not_eligible` / `instance_create_profile_unsupported` | Убедитесь, что целевой узел в состоянии `online`, Docker готов к работе и поддерживается выбранный профиль нагрузки. |
| `instance_power_acknowledged_not_persisted` / `instance_reinstall_acknowledged_not_persisted` | Агент выполнил действие, но запись состояния в БД задержалась или завершилась сбоем — проверьте `postgresql.service` и логи `reinstall_worker`. |
| `reconciling` *(состояние инстанса)* | Инстанс находится в процессе Preserving Reinstall или переноса. Проверьте `journalctl -u novus-panel` и `<dirname(state)>/reinstall-receipts`. |
| `instance_transfer_*` | Убедитесь, что все 8 флагов `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (на агенте) и `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (на панели) включены (по умолчанию `false`). |
| `swap_requires_primary_and_reserve` | Перед переключением к инстансу должны быть привязаны оба сетевых канала — `primary` и `reserve`. |
| `pty_instance_required` *(UI в `/terminal`)* | Автономный `/terminal` является просмотрщиком логов (`buildSocketUrl()` возвращает `null`). Для живого PTY откройте **`/dockers/servers/:id` → Console** (`InstanceConsole.vue`). |
| `pty_origin_denied` | Добавьте `https://panel.domain.com` в `NOVUS_PTY_ALLOWED_ORIGINS` на `novus-panel`. |
| `sftp_authorization_contract_unavailable` / `sftp_node_proof_invalid` | Проверьте секрет/состояние сопряжения узла и `NOVUS_AGENT_INGRESS_SIGNING_SECRET` (если задан). |
| `ghcr_pat_not_configured` | Задайте учетные данные для загрузки из GHCR при развертывании приватных образов контейнеров. |
| `legacy_ipc_removed` (`410 Gone`, `agent-core`) | Клиент обратился к устаревшему HTTP IPC (`/ipc`, `/api/v1/ipc`); перейдите на подписанный gRPC `novus.agent.v1`. |
| `unsupported_platform` (`agent-core`) | `UpdateAgent` поддерживает только `linux/amd64` и `linux/arm64`. |
| `upload_https_listener_config_incomplete` (`agent-core`) | Задайте все 4 переменные `NOVUS_AGENT_UPLOAD_*` либо снимите все 4. |
| `upload_tls_key_permissions_insecure` (`agent-core`) | Выполните `chmod 0600 <NOVUS_AGENT_UPLOAD_TLS_KEY>` и перезапустите `novus-agent`. |

### `databases` и `backups`
| Код(ы) | Причина и решение |
| --- | --- |
| `database_restore_transfer_failed` / `database_migration_secure_channel_invalid` | Убедитесь, что **mTLS** (`NOVUS_AGENT_GRPC_CLIENT_CA`) включен и на панели, и на агенте; проверьте свободное место на диске и Nginx `proxy_read_timeout 620s`. |
| `database_{create,drop,export,restore}_agent_unavailable` | Целевой узел не в сети или отсутствует контракт исполнителя `database.*`. |
| `target_db_engine_unsupported` / `target_host_invalid` / `target_ssh_user_invalid` | Проверьте СУБД (`mariadb`/`postgres`), а также синтаксис целевого хоста и имени пользователя SSH. |
| `backup_restore_drill_unsupported_artifact` / `backup_restore_drill_payload_forbidden` | Убедитесь, что выбранный `artifact_id` поддерживает Restore Drill, и исключите запрещенные поля переопределения. |
| `backup_plan_source_not_dispatchable` | Проверьте, что исходный целевой объект все еще существует и целевой узел объявляет `backup.dispatch.durable.v1`. |
| `platform_backup_restore_required` | У вызывающего пользователя нет права `platform.backup.restore` (прямое у `admin`, наследуется `global_admin`/`system_admin`). |

### `users`, `iam`, `profile`, `settings`, `nomenclature`, `branding`, `scheduler`, `monitoring`, `ims` и `runtime`
| Код(ы) | Причина и решение |
| --- | --- |
| `iam_system_role_protected` / `iam_policy_group_system_protected` | Встроенные роли (7 предустановленных) и системные группы политик нельзя изменять или удалять. |
| `cannot_impersonate` / `impersonate_forbidden` | Целевая учетная запись защищена или у вызывающего недостаточно прав для имперсонации. |
| `order_already_decided` | Заявка на доступ уже была одобрена или отклонена. |
| `cannot_unlink_last_login_method` / `username_taken` / `current_password_invalid` | Стандартные защитные проверки профиля в `internal/domains/profile`. |
| `counter_value_would_repeat_id` (`409`) | Попытка снизить счетчик номенклатуры ниже уже выданного максимального значения (`0015`). Увеличьте значение или оставьте без изменений. |
| `encrypted_setting_protected` / `settings_cipher_unavailable` / `settings_passphrase_invalid` | Зашифрованные настройки требуют корректной загрузки `master.sealed` и действительной парольной фразы для экспорта/импорта. |
| `branding_invalid_asset` / `branding_invalid_theme` | Загрузите безопасный файл размером `<= 3 MiB`; допустимые ID тем содержат только `[a-z0-9_-]` (`themes.css` сопоставляет псевдонимы `neon_blue`/`neon-blue` и `midnight`/`nebula`). |
| `scheduler_agent_contract_missing` | Задайте `NOVUS_AGENT_PANEL_URL` и общий секрет/токен на узле агента, чтобы подключался `panel_command_worker`. |
| `unsupported_kind` *(monitoring)* | Допустимые типы проверок строго `http`, `tcp`, `ping`, `dns`, `a2s` (не `docker`). |
| `telegram_not_configured` / `telegram_delivery_failed` | Настройте `TELEGRAM_BOT_TOKEN` и `TELEGRAM_CHAT_ID` в разделе «Настройки → Интеграции». |
| `nova_not_configured` (`503`) | Ожидаемое состояние безопасного отказа (fail-closed), когда `ai.nova_endpoint` / `ai.nova_api_key` не заданы. |
| `websites_*` / защита от конфликтов Nginx | Устраните дубликаты `server_name`, `default_server` или `limit_req_zone` в `/etc/nginx/sites-enabled/` и `/etc/nginx/conf.d/`. |
| `legacy_php_bootstrap_removed` (`novus-installer`) | На шаге 16 выбрано восстановление, интеграции/защитный вход или Cloudflare KMS. Запустите повторно со свежей установкой (Fresh Install), `tier1_hybrid_auto_unseal` и пустыми необязательными интеграциями. |

---

## 4. Сценарии экстренного восстановления

### Сброс заблокированного начального администратора (`NID-0000000`)
```bash
sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
  /usr/local/bin/novus-id recover-panel-password NID-0000000
```
*(Требуется локальный Unix-сокет PostgreSQL `/var/run/postgresql:5432`.)*

### Выход из цикла перенаправлений SSO (`enforce_panel_login`)
1. Откройте **`https://panel.domain.com/login?local=1`**.
2. Войдите локально с паролем или Passkey.
3. Откройте **Настройки → SSO** (`SsoSettingsView.vue`), исправьте Issuer/Client ID/Secret, нажмите **Probe** или отключите `enforce_panel_login`.
4. Если в `/etc/novus/secrets/novus-panel.env` было задано `NOVUS_SSO_ONLY=true`, измените значение на `false` и выполните `sudo systemctl restart novus-panel`.

### Ошибка распечатывания `master.sealed` после миграции ВМ
`NOVUS_HYBRID_AUTO_UNSEAL_V1` привязывает `master.sealed` к `SHA-256(machine_id + primary_mac)`. Восстановите исходный `/etc/machine-id` и основной MAC-адрес либо заново запечатайте ключ из автономной резервной копии мастер-ключа с помощью `novus-panel rotate-master-key`.

### Ручная проверка конфликтов Nginx
```bash
grep -rnE "server_name|default_server|limit_req_zone" /etc/nginx/sites-enabled/ /etc/nginx/conf.d/
sudo nginx -t
```
