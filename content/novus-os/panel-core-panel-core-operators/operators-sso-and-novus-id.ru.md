---
id: operator-runbook-sso
cluster: novus-os
category: panel-core-panel-core-operators
order: 20
status: active
version: 0.12.1-dev
title: Регламент — SSO, внешний OIDC и TLS для NOVUS•ID
description: Регламент первого дня для настройки динамического внешнего OIDC с горячей
  перезагрузкой, разделённого интерфейса собственного IdP, enforce_panel_login, экстренного
  доступа ?local=1 и настройки TLS/Nginx для NOVUS•ID в один клик.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/sso-and-novus-id.md
managed_by: sync_private_docs
---
# Регламент: SSO, внешний OIDC и TLS для NOVUS•ID

- **Предварительные условия:** действующие DNS-записи `A` для `panel.domain.com` и `id.domain.com`; активная сессия `global_admin` / `system_admin`.
- **Риск:** высокий — некорректная настройка `enforce_panel_login` может заблокировать стандартный вход через браузер (держите под рукой процедуру экстренного входа `?local=1`).

## 1. Собственный IdP и внешний OIDC (`628aa8d`)

Откройте **Администрирование → Настройки → Аутентификация (SSO)**:

- **Собственный IdP (`novus-id`):** управляет учётными записями напрямую на `https://id.domain.com`. Используйте **настройку TLS/Nginx в один клик** (`2674232`), чтобы автоматизировать конфигурацию обратного прокси Nginx и TLS-сертификата для домена IdP через сопряжённый локальный агент.
- **Внешний OIDC (`sso_external`):** хранится динамически в таблице PostgreSQL `panel_settings` и **перезагружается на лету** без перезапуска `novus-panel`. Укажите:
  - Issuer URL (например, `https://sso.domain.com`)
  - Client ID и Client Secret
  - Redirect URI: `https://panel.domain.com/api/auth/sso/callback`
  - Нажмите **Проверить (Probe)** (`POST /api/novusid/admin/external/probe`) для проверки метаданных discovery перед включением.

**Сроки жизни токенов и протоколы `novus-id`:** код авторизации — **`2m`**, токен доступа — **`5m`**, токен обновления — **`24h`**, `RS256` + `PKCE S256`, области действия `openid`, `profile`, `email`, `account.manage`, типы грантов `authorization_code`, `refresh_token`, `client_credentials`. Переопределите `NOVUS_ID_PUBLIC_SITE` в `/etc/novus/secrets/novus-id.env`, чтобы управлять перенаправлением `GET /`.

**Поддерживаемые социальные провайдеры:** `telegram`, `steam`, `google`, `discord`, `github`, `microsoft`, `gitlab`, `apple`, `custom_oidc`. Канонический callback: `https://id.domain.com/auth/social/callback`.

## 2. Принудительный вход через SSO (`enforce_panel_login`, `a8d7e8e`)

1. Полностью протестируйте вход через SSO в окне инкогнито браузера **до** включения принудительного режима.
2. Переключите **`enforce_panel_login`** в Настройках (или задайте `NOVUS_SSO_ONLY=true` в `novus-panel.env`, если предпочтительна блокировка на уровне переменных окружения).
3. Убедитесь, что неаутентифицированные посетители `https://panel.domain.com/` перенаправляются к IdP и после входа возвращаются в панель.

## 3. Проверка

```bash
curl -sfS "https://id.domain.com/.well-known/openid-configuration" | jq '{issuer, authorization_endpoint, token_endpoint, jwks_uri}'
```

Убедитесь, что в Nginx активны ограничения частоты запросов (`12r/m` для аутентификации, `120r/m` для `/oauth/token`) и директива `access_log off` на callback-маршрутах SSO.

## 4. Откат и аварийное восстановление

1. Откройте `https://panel.domain.com/login?local=1`.
2. Войдите под локальной учётной записью администратора (Passkey или пароль).
3. Отключите `enforce_panel_login` или исправьте поля issuer/client в `sso_external` в Настройках.
4. Если в `novus-panel.env` было задано `NOVUS_SSO_ONLY=true`, измените значение на `false` и выполните `systemctl restart novus-panel`.
