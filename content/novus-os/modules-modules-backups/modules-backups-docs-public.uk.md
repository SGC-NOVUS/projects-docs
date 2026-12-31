---
id: module-backups-public
cluster: novus-os
category: modules-modules-backups
order: 20
status: active
version: 1.1.0
title: Резервні копії, знімки та перевірки відновлення (Restore Drill) — Публічне
  зведення
description: 'Координує знімки томів, резервні копії вебсайтів і баз даних, заплановані
  плани резервного копіювання, очищення за строком зберігання, зашифровані віддалені
  хмарні шлюзи (локальне сховище та Zero-Knowledge...'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/public.en.md
managed_by: sync_private_docs
---
# Резервні копії, знімки та перевірки відновлення (Restore Drill)

- **ID модуля:** `backups`
- **Статус:** Активний (Go control-plane)
- **Версія:** `1.1.0` (у реєстрі: `1.0.0`)
- **Режим середовища виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 34 шляхи (36 операцій)

## Зведення

Координує знімки томів, резервні копії вебсайтів і баз даних, заплановані плани резервного копіювання, очищення за строком зберігання, зашифровані віддалені хмарні шлюзи (локальне сховище та сховища Zero-Knowledge), підписані посилання на завантаження, захист блокуванням/розблокуванням та автоматизовані перевірки відновлення (Restore Drill).

## Можливості

- Створення резервних копій на запит для сайтів (`/api/backups/site`, `/site/queue`), баз даних (`/api/backups/db`, `/db/queue`) та екземплярів контейнерів (`/api/backups/instance`).
- Визначення багаторазових планів резервного копіювання (`/api/backup-plans*`) із розкладом cron/інтервалами, вибором цільового сховища, лімітами зберігання та ручним запуском.
- Відновлення знімків сайтів, баз даних і екземплярів (`restore/site`, `restore/db`, `instance/restore`), а також копіювання webroot (`artifacts/{id}/webroot-copy`).
- Блокування та розблокування критичних базових знімків (`instance/lock`, `instance/unlock`), щоб `retention_purge` не міг їх видалити.
- Керування бекендами зберігання резервних копій (`/api/backups/storages*`): створення, оновлення, перевірка зв'язності, ініціалізація OAuth, генерація SSH-ключів, очищення застарілих артефактів і перегляд запусків доставки.
- Запуск автоматизованих перевірок відновлення Restore Drill (`restore-drills/`), що перевіряють цілісність резервної копії в ізольованому тимчасовому каталозі з подальшим очищенням.

## Поточні обмеження та примітки

- В архіві релізу `releases/backups/1.1.0/` відсутній файл підпису `.sig.json`; повторно підпишіть архів перед увімкненням `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- У `registry/index.json` досі зазначено версію `1.0.0`, тоді як у `module.json` на диску — `1.1.0`.
- Застарілі PHP-файли в `src/Backend/` замінено на `panel-core/core-go/internal/domains/backups`.

## Дозволи

- `platform.backups.read`
- `platform.backups.manage`
