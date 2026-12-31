---
id: operator-runbook-sso
cluster: novus-os
category: panel-core-panel-core-operators
order: 20
status: active
version: 0.12.1-dev
title: Регламент — SSO, зовнішній OIDC та TLS для NOVUS•ID
description: Регламент першого дня для налаштування динамічного зовнішнього OIDC
  із гарячим перезавантаженням, розділеного інтерфейсу власного IdP, enforce_panel_login,
  екстреного доступу ?local=1 та налаштування TLS/Nginx для NOVUS•ID в один клік.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/sso-and-novus-id.md
managed_by: sync_private_docs
---
# Регламент: SSO, зовнішній OIDC та TLS для NOVUS•ID

- **Передумови:** чинні DNS-записи `A` для `panel.domain.com` та `id.domain.com`; активна сесія `global_admin` / `system_admin`.
- **Ризик:** високий — некоректне налаштування `enforce_panel_login` може заблокувати стандартний вхід через браузер (тримайте напоготові процедуру екстреного входу `?local=1`).

## 1. Власний IdP та зовнішній OIDC (`628aa8d`)

Відкрийте **Адміністрування → Налаштування → Автентифікація (SSO)**:

- **Власний IdP (`novus-id`):** керує обліковими записами безпосередньо на `https://id.domain.com`. Використовуйте **налаштування TLS/Nginx в один клік** (`2674232`), щоб автоматизувати конфігурацію зворотного проксі Nginx і TLS-сертифіката для домену IdP через сполучений локальний агент.
- **Зовнішній OIDC (`sso_external`):** зберігається динамічно в таблиці PostgreSQL `panel_settings` і **перезавантажується на льоту** без перезапуску `novus-panel`. Укажіть:
  - Issuer URL (наприклад, `https://sso.domain.com`)
  - Client ID та Client Secret
  - Redirect URI: `https://panel.domain.com/api/auth/sso/callback`
  - Натисніть **Перевірити (Probe)** (`POST /api/novusid/admin/external/probe`), щоб перевірити метадані discovery перед увімкненням.

**Строки дії токенів і протоколи `novus-id`:** код авторизації — **`2m`**, токен доступу — **`5m`**, токен оновлення — **`24h`**, `RS256` + `PKCE S256`, області дії `openid`, `profile`, `email`, `account.manage`, типи грантів `authorization_code`, `refresh_token`, `client_credentials`. Перевизначте `NOVUS_ID_PUBLIC_SITE` у `/etc/novus/secrets/novus-id.env`, щоб керувати перенаправленням `GET /`.

**Підтримувані соціальні провайдери:** `telegram`, `steam`, `google`, `discord`, `github`, `microsoft`, `gitlab`, `apple`, `custom_oidc`. Канонічний callback: `https://id.domain.com/auth/social/callback`.

## 2. Примусовий вхід через SSO (`enforce_panel_login`, `a8d7e8e`)

1. Повністю протестуйте вхід через SSO у вікні інкогніто браузера **до** ввімкнення примусового режиму.
2. Перемкніть **`enforce_panel_login`** у Налаштуваннях (або задайте `NOVUS_SSO_ONLY=true` у `novus-panel.env`, якщо потрібне блокування на рівні змінних середовища).
3. Переконайтеся, що неавтентифіковані відвідувачі `https://panel.domain.com/` перенаправляються до IdP і після входу повертаються до панелі.

## 3. Перевірка

```bash
curl -sfS "https://id.domain.com/.well-known/openid-configuration" | jq '{issuer, authorization_endpoint, token_endpoint, jwks_uri}'
```

Переконайтеся, що в Nginx активні обмеження частоти запитів (`12r/m` для автентифікації, `120r/m` для `/oauth/token`) і директива `access_log off` на callback-маршрутах SSO.

## 4. Відкат та аварійне відновлення

1. Відкрийте `https://panel.domain.com/login?local=1`.
2. Увійдіть під локальним обліковим записом адміністратора (Passkey або пароль).
3. Вимкніть `enforce_panel_login` або виправте поля issuer/client у `sso_external` у Налаштуваннях.
4. Якщо у `novus-panel.env` було задано `NOVUS_SSO_ONLY=true`, змініть значення на `false` і виконайте `systemctl restart novus-panel`.
