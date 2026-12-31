---
id: module-loader-manual
cluster: novus-os
category: modules-modules-loader
order: 40
status: deferred-v1.1
version: 1.0.0
title: "Loader Studio — руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля loader."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/manual.md
managed_by: sync_private_docs
---
# Loader Studio — руководство пользователя и оператора

> **Статус:** Отложен до v1.1 (fail-closed в Go) · **ID модуля:** `loader` · **Версия:** `1.0.0`

## 1. Обзор

Планируемый модуль доставки контента, кэширования игровых ресурсов FastDL, транскодирования, DNS-провижининга коротких ссылок и временного доступа по SFTP. Устаревшие ресурсы PHP и Vue остаются в дереве модулей, однако `panel-core` явно исключает все эндпоинты `/api/loader/*` в релизе на Go.

## 2. Необходимые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.loader.manage` (добавлено в `0014`, выполнение отложено до v1.1)
- `platform.loader.publish` (добавлено в `0014`, выполнение отложено до v1.1)

> **Примечание об инициализации ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных привилегий**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.loader.read`
- `platform.loader.manage`

Критичные операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая свежую проверку TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. На текущий момент используйте **Resources -> Files** (VFS) или SFTP (`:2022`) для загрузки ресурсов и **Infrastructure -> Websites** (статический пресет Nginx) для HTTP-хостинга FastDL.
2. Отслеживайте статус v1.1 в `panel-core/docs/knowledge-base/known-limitations.md`.

## 4. Переменные окружения и параметры среды выполнения

- Нет обязательных переменных окружения, специфичных для модуля.

## 5. Активные эндпоинты Control-Plane (0 путей)

Полные схемы запросов/ответов и определения компонентов см. в [openapi.yaml](openapi.yaml).

В `panel-core` `0.12.1-dev` нет активных HTTP-маршрутов Go для этого модуля (`docs/openapi.yaml` содержит `paths: {}`).

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| 404 на `/api/loader/*` или отсутствует пункт в боковом меню | Ожидаемое поведение в `0.12.1-dev`; модуль Loader Studio отложен до v1.1. |

## 7. Известные ограничения и особенности

- Отложен до v1.1 — ноль активных маршрутов Go и ноль путей OpenAPI 3.1 (`paths: {}`).
- Устаревшие файлы PHP в `src/Backend/` являются неисполняемыми справочными артефактами.

## 8. Связанные руководства

- `panel-core/docs/knowledge-base/known-limitations.md`
- `panel-core/docs/user/resources-workflows.md`
