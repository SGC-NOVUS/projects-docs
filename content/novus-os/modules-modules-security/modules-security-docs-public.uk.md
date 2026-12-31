---
id: module-security-public
cluster: novus-os
category: modules-modules-security
order: 20
status: active
version: 1.0.0
title: "Центр безпеки, автентифікація, міжмережевий екран і майстер-ключ — публічний підсумок"
description: "Об'єднує засоби захисту платформи (міжмережевий екран UFW, джейли та розблокування Fail2Ban, перегляд конфігурації SSH, Security Entrance, перевірку працездатності/ініціалізацію/відновлення майстер-ключа, Cloudflare KMS..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/public.en.md
managed_by: sync_private_docs
---
# Центр безпеки, автентифікація, міжмережевий екран і майстер-ключ

- **ID модуля:** `security`
- **Статус:** Активний (Go Control-Plane)
- **Версія:** `1.0.0` (реєстр: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 54 шляхи (55 операцій)

## Короткий опис

Об'єднує засоби захисту платформи (міжмережевий екран UFW, джейли та розблокування Fail2Ban, перегляд конфігурації SSH, Security Entrance, перевірку працездатності/ініціалізацію/відновлення майстер-ключа, розгортання Cloudflare KMS, ротацію секретів) разом із локальним входом до панелі, TOTP MFA, WebAuthn Passkeys, API-ключами, входом через соціальні провайдери та callback-ендпоінтами клієнта OIDC SSO.

## Можливості

- Перегляд і керування правилами міжмережевого екрана UFW на вузлі, а також його увімкнення й вимкнення (`/api/security/firewall/*`).
- Перелік джейлів Fail2Ban, перевірка статусу та зняття блокування з IP-адрес (`/api/security/fail2ban/*`).
- Перегляд конфігурації SSH (`/ssh/config`), керування Security Entrance (`/entrance`, `/entrance/save`) і перевірка статусу 2FA (`/2fa/*`).
- Моніторинг центру безпеки (`/hub`), перевірка працездатності/ініціалізація/ключ відновлення майстер-ключа, розгортання Cloudflare KMS і ротація секретів (`/secrets/rotate`).
- Обробка входу до панелі, TOTP, WebAuthn Passkeys, API-ключів, соціальних провайдерів, а також запуску, callback і MFA для OIDC SSO (`/api/auth/*`, `GET /api/client/account`).

## Поточні обмеження та застереження

- `modules/security/docs/legacy/` містить два історичні Markdown-файли російською мовою (виключені з публічного експорту в `projects-docs`).
- Запечатування через TPM2 (`tier3_tpm2_hardware_sealing`), згадуване в застарілих класах PHP, **не реалізовано** в Go-завантажувачі `novus-installer`.

## Дозволи

- `platform.security.read`
- `platform.security.manage`
