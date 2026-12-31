---
id: panel-core-troubleshooting
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 30
status: active
version: 0.12.1-dev
title: Усунення несправностей і повний реєстр кодів помилок
description: 'Вичерпні сценарії діагностики за симптомами та реальний каталог JSON-кодів помилок Go, що охоплює всі 22 Go-домени panel-core, novus-id, novus-agent, novus-installer і PostgreSQL 18.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/TROUBLESHOOTING.md
managed_by: sync_private_docs
---
# Усунення несправностей і повний реєстр кодів помилок

Цей реєстр систематизує **реальні JSON-коди помилок**, які безпосередньо повертають `panel-core/core-go/internal/`, `novus-id`, `agent-core` і `novus-installer`, разом із першопричинами та точними командами відновлення.

---

## 1. Команди первинної діагностики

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

## 2. Міждоменні коди HTTP та автентифікації

| Код помилки | HTTP | Значення й усунення |
| --- | :---: | --- |
| `invalid_json` | `400` | Тіло запиту містить некоректний JSON або порушує строгий розбір полів (`DisallowUnknownFields`). |
| `method_not_allowed` | `405` | Невірний HTTP-метод для зареєстрованого маршруту Go mux. |
| `panel_token_required` / `invalid_panel_token` | `401` | Відсутній, прострочений або недійсний файл cookie `__Host-novus-session` чи API-ключ Bearer. Виконайте повторний вхід на `/login`. |
| `permission_denied` / `forbidden` | `403` | В автентифікованого користувача відсутній потрібний ключ прав (перевірте призначення `0014`/`0029`/`0042`; зауважте, що `db_manager` і `platform.registry.*` початково не мають прямих наданих прав). |
| `step_up_required` | `423` | Для чутливої дії потрібне свіже підтвердження 6-значним TOTP-кодом. Пройдіть модальне вікно step-up (`POST /api/auth/mfa/verify`) і повторіть запит. |
| `identity_authorization_unavailable` / `panel_auth_unavailable` | `503` | БД або сервісна залежність автентифікації/IAM недоступна; перевірте `postgresql.service` і DSN для `novus_id`. |
| `database_unavailable` | `503` | Не вдалося підключитися до PostgreSQL 18; перевірте `systemctl status postgresql` і облікові дані DSN. |
| `not_found` | `404` | Маршрут або ідентифікатор цільового ресурсу не існує (також повертається для відкладених до v1.1 шляхів `bots`/`loader`/`matrices`). |

---

## 3. Повний каталог кодів помилок Go-доменів

### `security` та автентифікація панелі
| Код(и) | Причина й рішення |
| --- | --- |
| `api_key_browser_session_required` | Для створення та керування API-ключами потрібна інтерактивна сесія браузера (а не інший API-ключ). |
| `api_key_generate_failed` / `api_key_not_found` / `api_key_required` | Перевірте з’єднання з БД, переконайтеся, що ID ключа існує та не відкликаний, або передайте `Authorization: Bearer <KEY>`. |
| `auth_origin_denied` | Заголовок `Origin` запиту не відповідає дозволеному джерелу панелі. |
| `cloudflare_kms_deploy_failed` | Перевірте області дії API-токена Cloudflare та ID акаунта в розділі «Налаштування → Безпека». |
| `invalid_credentials` / `invalid_totp_secret` / `mfa_type_required` | Перевірте логін/пароль (активний захист за часом із фіктивним хешем), формат секрету TOTP і `type: "totp"`. |
| `rate_limited` | Спрацювало обмеження частоти запитів/захист від підбору; дочекайтеся завершення вікна або перевірте межі Nginx і модуля `settings` (security entrance). |
| `sso_unavailable` | Зовнішній постачальник OIDC недоступний або метадані виявлення некоректні. Використайте **`https://panel.domain.com/login?local=1`** для екстреного локального входу та перевірте через `/api/novusid/admin/external/probe`. |
| `identity_mfa_unavailable` | Спроба входу під `system_admin` без зареєстрованого WebAuthn Passkey. Зареєструйте його через `novus-panel bootstrap-passkey <NID>` або використайте `global_admin` для початкового розгортання. |

### `novusid` (автономний постачальник OIDC і портал облікового запису)
| Код(и) | Причина й рішення |
| --- | --- |
| `oauth_app_limit_reached` | Користувач досяг квоти у **`10`** власних OAuth2-застосунків (`0082`). Видаліть невикористовувані застосунки в розділі «Портал облікового запису → OAuth-застосунки». |
| `oauth_app_name_required` / `oauth_app_not_found` / `oauth_app_redirect_invalid` | Назва — не більше `120` рун; redirect URI — не більше `8`, **лише HTTPS**, максимум `512` символів, без userinfo та `#fragment`. |
| `cannot_unlink_last_method` | Неможливо відв’язати останній спосіб входу (спочатку додайте пароль, Passkey або іншого постачальника). |
| `password_too_short` | Пароль порталу облікового запису має містити **`12–72` байти**. |
| `passkey_origin_mismatch` / `passkey_rpid_mismatch` | Переконайтеся, що `NOVUS_ID_PASSKEY_ORIGIN` точно збігається з `https://id.domain.com` (без кінцевого слеша). |
| `passkey_challenge_invalid` / `passkey_credential_not_found` / `passkey_failed` / `passkey_unavailable` | Повторіть реєстрацію/вхід; переконайтеся, що браузер підтримує WebAuthn через HTTPS. |
| `otp_invalid` / `otp_not_found` / `otp_not_verified` / `recovery_token_invalid` | OTP прострочений або введений з помилкою; перевірте доставку через поштовий шлюз (`mail_delivery_failed` / `mail_gateway_not_configured`). |
| `registration_disabled` | `NOVUS_ID_REGISTRATION_ENABLED` має значення `false` (очікувано для закритих установок). |
| `social_already_linked` / `social_callback_invalid` / `social_state_invalid` / `social_token_exchange_failed` | Перевірте облікові дані постачальника та redirect URI `https://id.domain.com/auth/social/callback`. |
| `telegram_credentials_missing` / `telegram_hmac_invalid` | Налаштуйте `bot_token` (або `client_id` + `client_secret`) і перевірте точність системного годинника. |
| `ownership_mfa_required` / `ownership_proof_required` / `step_up_required` | Пройдіть перевірку TOTP або коду відновлення перед зміною пароля чи чутливими оновленнями. |
| `insufficient_scope` / `unauthorized_client` / `unsupported_grant_type` / `invalid_grant` | Перевірте `allowed_grant_types` клієнта (`authorization_code`, `refresh_token`, `client_credentials`) і scope `account.manage`; пам’ятайте, що коди авторизації діють **`2m`**. |

### `novusidadmin` (адміністративний інтерфейс панелі для NOVUS•ID і зовнішнього SSO)
| Код(и) | Причина й рішення |
| --- | --- |
| `csrf_origin_mismatch` | Надсилайте змінювальні запити з відповідного джерела панелі (`https://panel.domain.com`). |
| `cannot_delete_system_client` | Попередньо створені системні клієнти (`novus-panel`, `novus-life`) захищені від видалення. |
| `redirect_uris_limit_exceeded` / `invalid_redirect_uri` / `invalid_grant_type` / `invalid_scope` | Виправте метадані OAuth2-клієнта (`ClientEditorModal.vue`). |
| `logo_ssrf_blocked` / `logo_too_large` / `logo_unsupported_mime` / `logo_svg_unsafe` / `logo_fetch_failed` | Завантажуйте безпечні файли `png`/`jpeg`/`webp`/`svg+xml`/`x-icon` напряму; віддалене завантаження за URL відхиляє приватні/loopback IP та небезпечну розмітку SVG. |
| `sso_issuer_invalid` / `issuer_domain_required` / `external_sso_*` | Укажіть коректний HTTPS URL видавця та запустіть `/api/novusid/admin/external/probe`. |
| `mail_gateway_not_configured` / `smtp_config_incomplete` / `resend_api_key_invalid` / `mail_test_failed` | Заповніть усі поля SMTP (хост/порт/TLS/автентифікація) або вкажіть коректний ключ Resend і повторіть тест. |

### `agents`, `instances`, `networkchannels`, `transport` і `terminal`
| Код(и) | Причина й рішення |
| --- | --- |
| `agent_contract_unavailable` | Агент недоступний, невідповідність mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`), розбіжність часу HMAC `>15s` або відсутній RPC. Запустіть `novus-grpc-probe` і перевірте `timedatectl`. |
| `instance_transfer_assignment_conflict` | Конфлікт одночасного перенесення/призначення, захищений функцією `SECURITY DEFINER` з міграції `0062`. Дочекайтеся завершення активного перенесення або перевірте журнали. |
| `instance_resource_quota_exceeded` | Зменште запитувані CPU/RAM/диск/swap або збільште квоту вузла (`SettingsNodesTab.vue`). |
| `instance_node_not_eligible` / `instance_create_profile_unsupported` | Переконайтеся, що цільовий вузол у стані `online`, Docker готовий до роботи й підтримується вибраний профіль навантаження. |
| `instance_power_acknowledged_not_persisted` / `instance_reinstall_acknowledged_not_persisted` | Агент виконав дію, але запис стану в БД затримався чи зазнав збою — перевірте `postgresql.service` і журнали `reinstall_worker`. |
| `reconciling` *(стан інстансу)* | Інстанс перебуває в процесі Preserving Reinstall або перенесення. Перевірте `journalctl -u novus-panel` і `<dirname(state)>/reinstall-receipts`. |
| `instance_transfer_*` | Переконайтеся, що всі 8 прапорців `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (на агенті) і `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (на панелі) увімкнені (типово `false`). |
| `swap_requires_primary_and_reserve` | Перед перемиканням до інстансу мають бути призначені обидва мережеві канали — `primary` і `reserve`. |
| `pty_instance_required` *(UI у `/terminal`)* | Автономний `/terminal` є переглядачем журналів (`buildSocketUrl()` повертає `null`). Для живого PTY відкрийте **`/dockers/servers/:id` → Console** (`InstanceConsole.vue`). |
| `pty_origin_denied` | Додайте `https://panel.domain.com` до `NOVUS_PTY_ALLOWED_ORIGINS` на `novus-panel`. |
| `sftp_authorization_contract_unavailable` / `sftp_node_proof_invalid` | Перевірте секрет/стан сполучення вузла та `NOVUS_AGENT_INGRESS_SIGNING_SECRET` (якщо задано). |
| `ghcr_pat_not_configured` | Задайте облікові дані для завантаження з GHCR під час розгортання приватних образів контейнерів. |
| `legacy_ipc_removed` (`410 Gone`, `agent-core`) | Клієнт звернувся до застарілого HTTP IPC (`/ipc`, `/api/v1/ipc`); перейдіть на підписаний gRPC `novus.agent.v1`. |
| `unsupported_platform` (`agent-core`) | `UpdateAgent` підтримує лише `linux/amd64` і `linux/arm64`. |
| `upload_https_listener_config_incomplete` (`agent-core`) | Задайте всі 4 змінні `NOVUS_AGENT_UPLOAD_*` або приберіть усі 4. |
| `upload_tls_key_permissions_insecure` (`agent-core`) | Виконайте `chmod 0600 <NOVUS_AGENT_UPLOAD_TLS_KEY>` і перезапустіть `novus-agent`. |

### `databases` і `backups`
| Код(и) | Причина й рішення |
| --- | --- |
| `database_restore_transfer_failed` / `database_migration_secure_channel_invalid` | Переконайтеся, що **mTLS** (`NOVUS_AGENT_GRPC_CLIENT_CA`) увімкнений і на панелі, і на агенті; перевірте вільне місце на диску та Nginx `proxy_read_timeout 620s`. |
| `database_{create,drop,export,restore}_agent_unavailable` | Цільовий вузол не в мережі або відсутній контракт виконавця `database.*`. |
| `target_db_engine_unsupported` / `target_host_invalid` / `target_ssh_user_invalid` | Перевірте СКБД (`mariadb`/`postgres`), а також синтаксис цільового хоста й імені користувача SSH. |
| `backup_restore_drill_unsupported_artifact` / `backup_restore_drill_payload_forbidden` | Переконайтеся, що вибраний `artifact_id` підтримує Restore Drill, і вилучіть заборонені поля перевизначення. |
| `backup_plan_source_not_dispatchable` | Перевірте, що вихідний цільовий об’єкт усе ще існує й цільовий вузол оголошує `backup.dispatch.durable.v1`. |
| `platform_backup_restore_required` | У користувача, що викликає операцію, немає права `platform.backup.restore` (пряме в `admin`, успадковується `global_admin`/`system_admin`). |

### `users`, `iam`, `profile`, `settings`, `nomenclature`, `branding`, `scheduler`, `monitoring`, `ims` і `runtime`
| Код(и) | Причина й рішення |
| --- | --- |
| `iam_system_role_protected` / `iam_policy_group_system_protected` | Вбудовані ролі (7 попередньо створених) і системні групи політик не можна змінювати чи видаляти. |
| `cannot_impersonate` / `impersonate_forbidden` | Цільовий обліковий запис захищено або в ініціатора недостатньо прав для імперсонації. |
| `order_already_decided` | Заявку на доступ уже було схвалено або відхилено. |
| `cannot_unlink_last_login_method` / `username_taken` / `current_password_invalid` | Стандартні захисні перевірки профілю в `internal/domains/profile`. |
| `counter_value_would_repeat_id` (`409`) | Спроба зменшити лічильник номенклатури нижче вже виданого максимального значення (`0015`). Збільште значення або залиште без змін. |
| `encrypted_setting_protected` / `settings_cipher_unavailable` / `settings_passphrase_invalid` | Зашифровані налаштування потребують коректного завантаження `master.sealed` і дійсної парольної фрази для експорту/імпорту. |
| `branding_invalid_asset` / `branding_invalid_theme` | Завантажте безпечний файл розміром `<= 3 MiB`; допустимі ID тем містять лише `[a-z0-9_-]` (`themes.css` пов’язує псевдоніми `neon_blue`/`neon-blue` і `midnight`/`nebula`). |
| `scheduler_agent_contract_missing` | Задайте `NOVUS_AGENT_PANEL_URL` і спільний секрет/токен на вузлі агента, щоб підключався `panel_command_worker`. |
| `unsupported_kind` *(monitoring)* | Допустимі типи перевірок строго `http`, `tcp`, `ping`, `dns`, `a2s` (не `docker`). |
| `telegram_not_configured` / `telegram_delivery_failed` | Налаштуйте `TELEGRAM_BOT_TOKEN` і `TELEGRAM_CHAT_ID` у розділі «Налаштування → Інтеграції». |
| `nova_not_configured` (`503`) | Очікуваний стан безпечної відмови (fail-closed), коли `ai.nova_endpoint` / `ai.nova_api_key` не задані. |
| `websites_*` / захист від конфліктів Nginx | Усуньте дублікати `server_name`, `default_server` або `limit_req_zone` у `/etc/nginx/sites-enabled/` і `/etc/nginx/conf.d/`. |
| `legacy_php_bootstrap_removed` (`novus-installer`) | На кроці 16 вибрано відновлення, інтеграції/захисний вхід або Cloudflare KMS. Повторіть запуск зі свіжою установкою (Fresh Install), `tier1_hybrid_auto_unseal` і порожніми необов’язковими інтеграціями. |

---

## 4. Сценарії екстреного відновлення

### Скидання заблокованого початкового адміністратора (`NID-0000000`)
```bash
sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
  /usr/local/bin/novus-id recover-panel-password NID-0000000
```
*(Потрібен локальний Unix-сокет PostgreSQL `/var/run/postgresql:5432`.)*

### Вихід із циклу перенаправлень SSO (`enforce_panel_login`)
1. Відкрийте **`https://panel.domain.com/login?local=1`**.
2. Увійдіть локально за паролем або Passkey.
3. Відкрийте **Налаштування → SSO** (`SsoSettingsView.vue`), виправте Issuer/Client ID/Secret, натисніть **Probe** або вимкніть `enforce_panel_login`.
4. Якщо в `/etc/novus/secrets/novus-panel.env` було задано `NOVUS_SSO_ONLY=true`, змініть значення на `false` і виконайте `sudo systemctl restart novus-panel`.

### Помилка розпечатування `master.sealed` після міграції ВМ
`NOVUS_HYBRID_AUTO_UNSEAL_V1` прив’язує `master.sealed` до `SHA-256(machine_id + primary_mac)`. Відновіть початковий `/etc/machine-id` та основну MAC-адресу або заново запечатайте ключ з автономної резервної копії майстер-ключа за допомогою `novus-panel rotate-master-key`.

### Ручна перевірка конфліктів Nginx
```bash
grep -rnE "server_name|default_server|limit_req_zone" /etc/nginx/sites-enabled/ /etc/nginx/conf.d/
sudo nginx -t
```
