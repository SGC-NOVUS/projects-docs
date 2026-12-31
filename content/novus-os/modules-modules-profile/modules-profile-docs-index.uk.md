---
id: module-profile-index
cluster: novus-os
category: modules-modules-profile
order: 10
status: active
version: 1.0.0
title: "Профіль оператора, Passkeys, API-ключі та SSH-ключі"
description: "Персональний робочий простір облікового запису всередині панелі (`/profile`) для оновлення відображуваних метаданих, аватара, імені користувача, пароля, активних сесій, прив'язаних соціальних профілів, підключених SSO..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/index.md
managed_by: sync_private_docs
---
# Профіль оператора, Passkeys, API-ключі та SSH-ключі

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `profile` · **Версія на диску:** `1.0.0` · **Версія в реєстрі:** `1.0.0`

Персональний робочий простір облікового запису всередині панелі (`/profile`) для оновлення відображуваних метаданих, аватара, імені користувача, пароля, активних сесій, прив'язаних соціальних профілів, підключених сервісів SSO, API-ключа Steam, клієнтських SSH-ключів, API-ключів (`GoAPIKeys.vue`) і WebAuthn Passkeys (`GoPasskeys.vue`).

## Ключові можливості

- Оновлювати поля профілю, ім'я користувача, пароль, аватар (`avatar`, `avatar/clear`) і необов'язковий API-ключ Steam (`steam/api-key`, `steam/api-key/clear`).
- Переглядати активні сесії та відкликати одну сесію або всі інші сесії (`sessions/revoke`, `sessions/revoke-others`).
- Керувати прив'язаними соціальними профілями (`social/unlink`) та авторизованими сервісами SSO (`sso/services`, `sso/services/revoke`).
- Генерувати, переглядати, додавати та видаляти особисті відкриті SSH-ключі (`/api/client/account/ssh-keys*`).
- Реєструвати та відкликати WebAuthn Passkeys (`GoPasskeys.vue`), а також API-ключі з обмеженою областю дії (`GoAPIKeys.vue`).

## Розділи документації

| Документ | Аудиторія | Вміст |
| --- | --- | --- |
| [Публічний огляд](public.en.md) | Усі користувачі | Короткий публічний огляд, що синхронізується з порталом документації |
| [Архітектура](architecture.md) | Інженери / SRE | Належність до Go Control-Plane, транспорт агента, зберігання у БД та експлуатаційні межі |
| [Посібник користувача та оператора](manual.md) | Користувачі / оператори / адміністратори | Дозволи, покрокові робочі процеси, змінні середовища та усунення несправностей |
| [Технічна специфікація](technical-spec.md) | Розробники / інтегратори | Перевірені метадані маніфесту, перелік вихідних файлів, усі 17 активних маршрутів та статус пакування |
| [Зріз OpenAPI 3.1](openapi.yaml) | Інтегратори | Машиночитний контракт (17 шляхів, 18 операцій, витягнутих із `panel-core`) |

## Пов'язана документація платформи

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
