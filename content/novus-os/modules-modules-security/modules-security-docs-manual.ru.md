---
id: module-security-manual
cluster: novus-os
category: modules-modules-security
order: 40
status: active
version: 1.0.0
title: "Центр безопасности, аутентификация, межсетевой экран и мастер-ключ — руководство пользователя и оператора"
description: Разрешения, пошаговые рабочие процессы эксплуатации, переменные конфигурации и устранение неполадок для модуля security.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/manual.md
managed_by: sync_private_docs
---
# Центр безопасности, аутентификация, межсетевой экран и мастер-ключ — руководство пользователя и оператора

> **Статус:** Активный (Go Control-Plane) · **ID модуля:** `security` · **Версия:** `1.0.0`

## 1. Обзор

Объединяет средства управления безопасностью платформы (межсетевой экран UFW, джейлы и разблокировка Fail2Ban, проверка конфигурации SSH, Security Entrance, диагностика/инициализация/восстановление мастер-ключа, развёртывание Cloudflare KMS, ротация секретов) вместе с локальным входом в панель, TOTP MFA, WebAuthn Passkeys, API-ключами, входом через соцсети и обратными вызовами клиента OIDC SSO.

## 2. Требуемые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `security.hub.view`
- `security.hub.rotate`
- `security.firewall.manage`
- `security.ssh.manage`
- `platform.api_token.reveal` (критическое)

> **Примечание о начальном заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает никаких дополнительных прямых прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.security.read`
- `platform.security.manage`

Критические операции изменения состояния могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повтором запроса.

## 3. Пошаговый рабочий процесс эксплуатации

1. **Проверка межсетевого экрана и Fail2Ban:** откройте **Administration -> Security**, убедитесь, что порт `9443/tcp` ограничен доверенными IP-адресами панели, а SSH (`22/tcp`) защищён с помощью Fail2Ban.
2. **Проверка состояния мастер-ключа:** убедитесь, что **Security Hub** сообщает о корректном состоянии `master.sealed`, и храните зашифрованную резервную копию вне хоста перед любой миграцией ВМ или заменой оборудования.
3. **Безопасная ротация секретов:** выполните инструкции из `panel-core/docs/operators/key-and-cert-rotation.md` перед вызовом `/api/security/secrets/rotate` или `novus-panel rotate-master-key`.

## 4. Переменные среды и элементы управления выполнением

- `NOVUS_MASTER_KEY_HYBRID_SEALED_PATH`
- `NOVUS_PANEL_JWT_SECRET`
- `NOVUS_SSO_ISSUER`
- `NOVUS_SSO_ONLY`
- `NOVUS_LICENSE_ENFORCEMENT`

## 5. Активные эндпоинты Control-Plane (54 пути)

Полные схемы запросов и ответов, а также определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/auth/api-keys` | GET /api/auth/api-keys |
| `POST` | `/api/auth/api-keys/delete` | POST /api/auth/api-keys/delete |
| `POST` | `/api/auth/api-keys/generate` | POST /api/auth/api-keys/generate |
| `POST` | `/api/auth/api-keys/revoke` | POST /api/auth/api-keys/revoke |
| `POST` | `/api/auth/login` | Вход в панель |
| `GET` | `/api/auth/login/{provider}` | GET /api/auth/login/{provider} |
| `POST` | `/api/auth/logout` | Очистка сессии браузера |
| `GET` | `/api/auth/me` | Получение текущего пользователя сессии |
| `POST` | `/api/auth/mfa/challenge` | POST /api/auth/mfa/challenge |
| `POST` | `/api/auth/mfa/enroll` | POST /api/auth/mfa/enroll |
| `GET` | `/api/auth/mfa/profile` | GET /api/auth/mfa/profile |
| `POST` | `/api/auth/mfa/register` | POST /api/auth/mfa/register |
| `POST` | `/api/auth/mfa/remove` | POST /api/auth/mfa/remove |
| `POST` | `/api/auth/mfa/verify` | POST /api/auth/mfa/verify |
| `POST` | `/api/auth/panel/login` | POST /api/auth/panel/login |
| `GET` | `/api/auth/panel/me` | GET /api/auth/panel/me |
| `POST` | `/api/auth/panel/totp/verify` | POST /api/auth/panel/totp/verify |
| `POST` | `/api/auth/passkeys/list` | Список активных Go Passkeys для текущей учётной записи |
| `POST` | `/api/auth/passkeys/login` | Вход с помощью Passkey и TOTP |
| `POST` | `/api/auth/passkeys/login/options` | Начало входа по Passkey |
| `POST` | `/api/auth/passkeys/register` | Завершение регистрации Go Passkey |
| `POST` | `/api/auth/passkeys/register/options` | Начало регистрации Go Passkey |
| `POST` | `/api/auth/passkeys/revoke` | Отзыв Go Passkey, принадлежащего текущей учётной записи |
| `POST` | `/api/auth/passkeys/verify` | Проверка зарегистрированного Passkey в текущей сессии |
| `POST` | `/api/auth/passkeys/verify/options` | Начало проверки Passkey для текущей сессии |
| `POST` | `/api/auth/password` | POST /api/auth/password |
| `GET` | `/api/auth/permissions-manifest` | GET /api/auth/permissions-manifest |
| `GET` | `/api/auth/social/callback` | GET /api/auth/social/callback |
| `GET` | `/api/auth/social/providers` | GET /api/auth/social/providers |
| `GET` | `/api/auth/social/redirect` | GET /api/auth/social/redirect |
| `POST` | `/api/auth/social/unlink` | POST /api/auth/social/unlink |
| `GET`, `POST` | `/api/auth/sso/callback` | GET /api/auth/sso/callback |
| `POST` | `/api/auth/sso/mfa` | Завершение локальной проверки 2FA панели после обратного вызова NOVUS-ID SSO |
| `GET` | `/api/auth/sso/start` | GET /api/auth/sso/start |
| `GET` | `/api/client/account` | Получение учётной записи, привязанной к Go API-ключу |
| `POST` | `/api/security/2fa/callback` | POST /api/security/2fa/callback |
| `GET` | `/api/security/2fa/status` | GET /api/security/2fa/status |
| `GET` | `/api/security/entrance` | GET /api/security/entrance |
| `POST` | `/api/security/entrance/save` | POST /api/security/entrance/save |
| `GET` | `/api/security/fail2ban/jails` | GET /api/security/fail2ban/jails |
| `GET` | `/api/security/fail2ban/status` | GET /api/security/fail2ban/status |
| `POST` | `/api/security/fail2ban/unban` | POST /api/security/fail2ban/unban |
| `POST` | `/api/security/firewall/add` | POST /api/security/firewall/add |
| `POST` | `/api/security/firewall/disable` | POST /api/security/firewall/disable |
| `POST` | `/api/security/firewall/enable` | POST /api/security/firewall/enable |
| `POST` | `/api/security/firewall/remove` | POST /api/security/firewall/remove |
| `GET` | `/api/security/firewall/status` | GET /api/security/firewall/status |
| `GET` | `/api/security/hub` | GET /api/security/hub |
| `POST` | `/api/security/hub/cloudflare-kms/deploy` | POST /api/security/hub/cloudflare-kms/deploy |
| `POST` | `/api/security/hub/init-master-key` | POST /api/security/hub/init-master-key |
| `GET` | `/api/security/hub/master-key/health` | GET /api/security/hub/master-key/health |
| `POST` | `/api/security/hub/recovery-key` | POST /api/security/hub/recovery-key |
| `POST` | `/api/security/secrets/rotate` | POST /api/security/secrets/rotate |
| `GET` | `/api/security/ssh/config` | GET /api/security/ssh/config |

## 6. Устранение неполадок

| Симптом / ошибка | Решение |
| --- | --- |
| `master.sealed` не удаётся распечатать после миграции ВМ | Изменилась аппаратная привязка `SHA-256(machine_id + primary_mac)`. Восстановите исходные `machine-id`/MAC или заново запечатайте ключ из офлайн-резервной копии с помощью `novus-panel rotate-master-key`. |
| `423 step_up_required` при выполнении действия безопасности | Пройдите проверку TOTP и повторите запрос в пределах окна повышенной аутентификации (step-up). |
| `sso_unavailable` или цикл перенаправлений | Перейдите по адресу `https://panel.domain.com/login?local=1`, чтобы обойти обязательное SSO и проверить настройки `sso_external`. |

## 7. Известные оговорки

- `modules/security/docs/legacy/` содержит два исторических файла Markdown на русском языке (исключены из публичного экспорта в `projects-docs`).
- Аппаратное запечатывание TPM2 (`tier3_tpm2_hardware_sealing`), упоминаемое в устаревших классах PHP, **не реализовано** в Go-загрузчике `novus-installer`.

## 8. Связанные руководства

- `panel-core/docs/user/administration.md`
- `panel-core/docs/security/hardening_guide.md`
- `panel-core/docs/operators/key-and-cert-rotation.md`
