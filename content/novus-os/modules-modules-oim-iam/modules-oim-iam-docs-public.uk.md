---
id: module-oim-iam-public
cluster: novus-os
category: modules-modules-oim-iam
order: 20
status: backend-only-in-modules
version: 1.0.0
title: "Керування доступом OIM / IAM — публічне резюме"
description: "Забезпечує керування ролями, перемикання привʼязок дозволів, динамічні групи політик OIM (умовні білі списки IP і правила покрокового підтвердження MFA) та правила доступу до шляхів VFS (`vfs_acces..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/public.en.md
managed_by: sync_private_docs
translation_status: translated
---
# Керування доступом OIM / IAM

- **ID модуля:** `oim-iam`
- **Статус:** Активний бекенд Go (`iam`) · Лише бекенд у дереві `modules`
- **Версія:** `1.0.0` (у реєстрі: `1.0.0`)
- **Режим середовища виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 16 шляхів (16 операцій)

## Резюме

Забезпечує керування ролями, перемикання привʼязок дозволів, динамічні групи політик OIM (умовні білі списки IP і правила покрокового підтвердження MFA) та правила доступу до шляхів VFS (`vfs_access_rules`). Бекенд Go активний у `panel-core`, тоді як `modules/modules/oim-iam/src/Frontend/` містить лише заглушку `style.css` розміром 49 байтів (UI розміщено всередині подань «Користувачі»/«Безпека» в `panel-core`).

## Можливості

- Отримання огляду IAM (`/api/iam/overview`), що охоплює ролі, дозволи та групи політик.
- Створення, перегляд, оновлення, видалення ролей і перемикання звʼязків «роль — дозвіл» (`/api/iam/role*`).
- Створення, перегляд, оновлення, видалення динамічних груп політик OIM і перемикання привʼязаних політик/ролей (`/api/iam/policy-group*`).
- Керування правилами доступу до шляхів VFS (`/api/iam/vfs-rules`, `/create`, `/delete`).

## Поточні обмеження та зауваження

- `src/Frontend/Oim/style.css` є 49-байтною заглушкою з коментарем (у каталозі цього модуля немає компонентів, подань або маршрутів Vue).
- Застарілий каталог `src/Backend/Modules/SecurityIAM/` дублює понад 85 не повʼязаних з IAM маршрутів із доменів `auth`, `sso`, `security`, `users` і `profile`.

## Дозволи

- `platform.iam.admin`
- `platform.access.manage`
