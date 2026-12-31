---
id: module-security-index
cluster: novus-os
category: modules-modules-security
order: 10
status: active
version: 1.0.0
title: "Центр безпеки, автентифікація, міжмережевий екран і майстер-ключ"
description: "Об'єднує засоби безпеки платформи (міжмережевий екран UFW, джейли та розблокування Fail2Ban, перегляд конфігурації SSH, Security Entrance, стан/ініціалізація/відновлення майстер-ключа, Cloudflare KMS..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/index.md
managed_by: sync_private_docs
---
# Центр безпеки, автентифікація, міжмережевий екран і майстер-ключ

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `security` · **Версія на диску:** `1.0.0` · **Версія в реєстрі:** `1.0.0`

Об'єднує засоби безпеки платформи (міжмережевий екран UFW, джейли та розблокування Fail2Ban, перегляд конфігурації SSH, Security Entrance, стан/ініціалізація/відновлення майстер-ключа, розгортання Cloudflare KMS, ротація секретів) разом із локальним входом до панелі, TOTP MFA, WebAuthn Passkey, API-ключами, входом через соцмережі та зворотними викликами OIDC SSO-клієнта.

## Ключові можливості

- Перегляд і керування правилами міжмережевого екрана UFW на вузлі, а також увімкненням/вимкненням його стану (`/api/security/firewall/*`).
- Перегляд списку джейлів Fail2Ban, їхнього статусу та розблокування IP-адрес (`/api/security/fail2ban/*`).
- Перегляд конфігурації SSH (`/ssh/config`), керування Security Entrance (`/entrance`, `/entrance/save`) і перевірка статусу 2FA (`/2fa/*`).
- Моніторинг центру безпеки (`/hub`), стану/ініціалізації/ключа відновлення майстер-ключа, розгортання Cloudflare KMS і ротації секретів (`/secrets/rotate`).
- Обробка входу до панелі, TOTP, WebAuthn Passkey, API-ключів, соціальних провайдерів і запуску/callback/MFA для OIDC SSO (`/api/auth/*`, `GET /api/client/account`).

## Розділи документації

| Документ | Аудиторія | Вміст |
| --- | --- | --- |
| [Публічне резюме](public.en.md) | Усі користувачі | Стислий публічний огляд, синхронізований із порталом документації |
| [Архітектура](architecture.md) | Інженери / SRE | Належність до Go Control-Plane, транспорт агента, сховище БД та експлуатаційні межі |
| [Посібник користувача й оператора](manual.md) | Користувачі / Оператори / Адміністратори | Дозволи, покроковий робочий процес, змінні середовища й усунення несправностей |
| [Технічна специфікація](technical-spec.md) | Розробники / Інтегратори | Перевірені метадані маніфесту, перелік вихідних файлів, усі 54 активні маршрути та статус пакування |
| [Зріз OpenAPI 3.1](openapi.yaml) | Інтегратори | Машиночитний контракт (54 шляхи, 55 операцій, витягнутих із `panel-core`) |

## Пов'язана документація платформи

- `panel-core/docs/user/administration.md`
- `panel-core/docs/security/hardening_guide.md`
- `panel-core/docs/operators/key-and-cert-rotation.md`
