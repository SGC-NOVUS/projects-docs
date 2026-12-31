---
id: module-oim-iam-public
cluster: novus-os
category: modules-modules-oim-iam
order: 20
status: backend-only-in-modules
version: 1.0.0
title: "Управление доступом OIM / IAM — публичное резюме"
description: "Обеспечивает управление ролями, переключение привязок разрешений, динамические группы политик OIM (условные белые списки IP и правила пошагового подтверждения MFA) и правила доступа к путям VFS (`vfs_acces..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/public.en.md
managed_by: sync_private_docs
translation_status: translated
---
# Управление доступом OIM / IAM

- **ID модуля:** `oim-iam`
- **Статус:** Активный бэкенд Go (`iam`) · Только бэкенд в дереве `modules`
- **Версия:** `1.0.0` (в реестре: `1.0.0`)
- **Режим среды выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 16 путей (16 операций)

## Резюме

Обеспечивает управление ролями, переключение привязок разрешений, динамические группы политик OIM (условные белые списки IP и правила пошагового подтверждения MFA) и правила доступа к путям VFS (`vfs_access_rules`). Бэкенд Go активен в `panel-core`, тогда как `modules/modules/oim-iam/src/Frontend/` содержит только заглушку `style.css` размером 49 байт (UI размещён внутри представлений «Пользователи»/«Безопасность» в `panel-core`).

## Возможности

- Получение обзора IAM (`/api/iam/overview`), охватывающего роли, разрешения и группы политик.
- Создание, просмотр, обновление, удаление ролей и переключение связей «роль — разрешение» (`/api/iam/role*`).
- Создание, просмотр, обновление, удаление динамических групп политик OIM и переключение привязанных политик/ролей (`/api/iam/policy-group*`).
- Управление правилами доступа к путям VFS (`/api/iam/vfs-rules`, `/create`, `/delete`).

## Текущие ограничения и замечания

- `src/Frontend/Oim/style.css` представляет собой 49-байтную заглушку с комментарием (в каталоге этого модуля нет компонентов, представлений или маршрутов Vue).
- Устаревший каталог `src/Backend/Modules/SecurityIAM/` дублирует более 85 не относящихся к IAM маршрутов из доменов `auth`, `sso`, `security`, `users` и `profile`.

## Разрешения

- `platform.iam.admin`
- `platform.access.manage`
