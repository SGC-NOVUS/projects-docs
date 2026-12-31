---
id: module-security-manual
cluster: novus-os
category: modules-modules-security
order: 40
status: active
version: 1.0.0
title: "Центр безпеки, автентифікація, міжмережевий екран і майстер-ключ — посібник користувача та оператора"
description: Дозволи, покрокові робочі процеси експлуатації, змінні конфігурації та усунення несправностей для модуля security.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/manual.md
managed_by: sync_private_docs
---
# Центр безпеки, автентифікація, міжмережевий екран і майстер-ключ — посібник користувача та оператора

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `security` · **Версія:** `1.0.0`

## 1. Огляд

Об'єднує засоби керування безпекою платформи (міжмережевий екран UFW, джейли та розблокування Fail2Ban, перевірка конфігурації SSH, Security Entrance, діагностика/ініціалізація/відновлення майстер-ключа, розгортання Cloudflare KMS, ротація секретів) разом із локальним входом у панель, TOTP MFA, WebAuthn Passkeys, API-ключами, входом через соцмережі та зворотними викликами клієнта OIDC SSO.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `security.hub.view`
- `security.hub.rotate`
- `security.firewall.manage`
- `security.ssh.manage`
- `platform.api_token.reveal` (критичний)

> **Примітка про початкове заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує жодних прямих додаткових дозволів**, доки адміністратор явно не призначить права `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.security.read`
- `platform.security.manage`

Чутливі операції зміни стану можуть повертати HTTP **`423 step_up_required`**, запитуючи свіжу перевірку TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес експлуатації

1. **Перевірка міжмережевого екрана та Fail2Ban:** відкрийте **Administration -> Security**, переконайтеся, що порт `9443/tcp` обмежено довіреними IP-адресами панелі, а SSH (`22/tcp`) захищено за допомогою Fail2Ban.
2. **Перевірка стану майстер-ключа:** переконайтеся, що **Security Hub** повідомляє про справний стан `master.sealed`, і зберігайте зашифровану резервну копію поза хостом перед будь-якою міграцією ВМ або заміною обладнання.
3. **Безпечна ротація секретів:** дотримуйтеся інструкцій із `panel-core/docs/operators/key-and-cert-rotation.md` перед викликом `/api/security/secrets/rotate` або `novus-panel rotate-master-key`.

## 4. Змінні середовища та елементи керування виконанням

- `NOVUS_MASTER_KEY_HYBRID_SEALED_PATH`
- `NOVUS_PANEL_JWT_SECRET`
- `NOVUS_SSO_ISSUER`
- `NOVUS_SSO_ONLY`
- `NOVUS_LICENSE_ENFORCEMENT`

## 5. Активні ендпоінти Control-Plane (54 шляхи)

Повні схеми запитів і відповідей, а також визначення компонентів див. у [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `GET` | `/api/auth/api-keys` | GET /api/auth/api-keys |
| `POST` | `/api/auth/api-keys/delete` | POST /api/auth/api-keys/delete |
| `POST` | `/api/auth/api-keys/generate` | POST /api/auth/api-keys/generate |
| `POST` | `/api/auth/api-keys/revoke` | POST /api/auth/api-keys/revoke |
| `POST` | `/api/auth/login` | Вхід до панелі |
| `GET` | `/api/auth/login/{provider}` | GET /api/auth/login/{provider} |
| `POST` | `/api/auth/logout` | Очищення сесії браузера |
| `GET` | `/api/auth/me` | Отримання поточного користувача сесії |
| `POST` | `/api/auth/mfa/challenge` | POST /api/auth/mfa/challenge |
| `POST` | `/api/auth/mfa/enroll` | POST /api/auth/mfa/enroll |
| `GET` | `/api/auth/mfa/profile` | GET /api/auth/mfa/profile |
| `POST` | `/api/auth/mfa/register` | POST /api/auth/mfa/register |
| `POST` | `/api/auth/mfa/remove` | POST /api/auth/mfa/remove |
| `POST` | `/api/auth/mfa/verify` | POST /api/auth/mfa/verify |
| `POST` | `/api/auth/panel/login` | POST /api/auth/panel/login |
| `GET` | `/api/auth/panel/me` | GET /api/auth/panel/me |
| `POST` | `/api/auth/panel/totp/verify` | POST /api/auth/panel/totp/verify |
| `POST` | `/api/auth/passkeys/list` | Список активних Go Passkeys для поточного облікового запису |
| `POST` | `/api/auth/passkeys/login` | Вхід за допомогою Passkey і TOTP |
| `POST` | `/api/auth/passkeys/login/options` | Початок входу за Passkey |
| `POST` | `/api/auth/passkeys/register` | Завершення реєстрації Go Passkey |
| `POST` | `/api/auth/passkeys/register/options` | Початок реєстрації Go Passkey |
| `POST` | `/api/auth/passkeys/revoke` | Відкликання Go Passkey, що належить поточному обліковому запису |
| `POST` | `/api/auth/passkeys/verify` | Перевірка зареєстрованого Passkey у поточній сесії |
| `POST` | `/api/auth/passkeys/verify/options` | Початок перевірки Passkey для поточної сесії |
| `POST` | `/api/auth/password` | POST /api/auth/password |
| `GET` | `/api/auth/permissions-manifest` | GET /api/auth/permissions-manifest |
| `GET` | `/api/auth/social/callback` | GET /api/auth/social/callback |
| `GET` | `/api/auth/social/providers` | GET /api/auth/social/providers |
| `GET` | `/api/auth/social/redirect` | GET /api/auth/social/redirect |
| `POST` | `/api/auth/social/unlink` | POST /api/auth/social/unlink |
| `GET`, `POST` | `/api/auth/sso/callback` | GET /api/auth/sso/callback |
| `POST` | `/api/auth/sso/mfa` | Завершення локальної перевірки 2FA панелі після зворотного виклику NOVUS-ID SSO |
| `GET` | `/api/auth/sso/start` | GET /api/auth/sso/start |
| `GET` | `/api/client/account` | Отримання облікового запису, прив'язаного до Go API-ключа |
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

## 6. Усунення несправностей

| Симптом / помилка | Вирішення |
| --- | --- |
| `master.sealed` не вдається розпечатати після міграції ВМ | Змінилася апаратна прив'язка `SHA-256(machine_id + primary_mac)`. Відновіть початкові `machine-id`/MAC або повторно запечатайте ключ з офлайн-резервної копії за допомогою `novus-panel rotate-master-key`. |
| `423 step_up_required` під час дії безпеки | Пройдіть перевірку TOTP і повторіть запит у межах вікна підвищеної автентифікації (step-up). |
| `sso_unavailable` або цикл переспрямувань | Перейдіть за адресою `https://panel.domain.com/login?local=1`, щоб обійти обов'язкове SSO й перевірити налаштування `sso_external`. |

## 7. Відомі застереження

- `modules/security/docs/legacy/` містить два історичні файли Markdown російською мовою (виключені з публічного експорту в `projects-docs`).
- Апаратне запечатування TPM2 (`tier3_tpm2_hardware_sealing`), згадане в застарілих класах PHP, **не реалізовано** в Go-завантажувачі `novus-installer`.

## 8. Пов'язані посібники

- `panel-core/docs/user/administration.md`
- `panel-core/docs/security/hardening_guide.md`
- `panel-core/docs/operators/key-and-cert-rotation.md`
