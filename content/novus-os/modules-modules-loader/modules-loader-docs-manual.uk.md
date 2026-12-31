---
id: module-loader-manual
cluster: novus-os
category: modules-modules-loader
order: 40
status: deferred-v1.1
version: 1.0.0
title: "Loader Studio — посібник користувача й оператора"
description: "Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля loader."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/manual.md
managed_by: sync_private_docs
---
# Loader Studio — посібник користувача й оператора

> **Статус:** Відкладено до v1.1 (fail-closed у Go) · **ID модуля:** `loader` · **Версія:** `1.0.0`

## 1. Огляд

Запланований модуль доставлення контенту, кешування ігрових ресурсів FastDL, транскодування, DNS-провіжинінгу коротких посилань і тимчасового доступу через SFTP. Застарілі ресурси PHP і Vue залишаються в дереві модулів, проте `panel-core` явно виключає всі кінцеві точки `/api/loader/*` у релізі на Go.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.loader.manage` (додано в `0014`, виконання відкладено до v1.1)
- `platform.loader.publish` (додано в `0014`, виконання відкладено до v1.1)

> **Примітка щодо ініціалізації ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.loader.read`
- `platform.loader.manage`

Чутливі операції змін можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжої перевірки TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес

1. Наразі використовуйте **Resources -> Files** (VFS) або SFTP (`:2022`) для завантаження ресурсів і **Infrastructure -> Websites** (статичний пресет Nginx) для HTTP-хостингу FastDL.
2. Відстежуйте статус v1.1 у `panel-core/docs/knowledge-base/known-limitations.md`.

## 4. Змінні середовища та параметри виконання

- Немає обов'язкових змінних середовища, специфічних для модуля.

## 5. Активні кінцеві точки Control-Plane (0 шляхів)

Повні схеми запитів/відповідей та визначення компонентів див. у [openapi.yaml](openapi.yaml).

У `panel-core` `0.12.1-dev` немає активних HTTP-маршрутів Go для цього модуля (`docs/openapi.yaml` містить `paths: {}`).

## 6. Усунення несправностей

| Симптом / Помилка | Рішення |
| --- | --- |
| 404 на `/api/loader/*` або відсутній пункт у бічному меню | Очікувана поведінка в `0.12.1-dev`; модуль Loader Studio відкладено до v1.1. |

## 7. Відомі обмеження та застереження

- Відкладено до v1.1 — нуль активних маршрутів Go та нуль шляхів OpenAPI 3.1 (`paths: {}`).
- Застарілі файли PHP у `src/Backend/` є невиконуваними довідковими артефактами.

## 8. Пов'язані посібники

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/user/resources-workflows.md`
