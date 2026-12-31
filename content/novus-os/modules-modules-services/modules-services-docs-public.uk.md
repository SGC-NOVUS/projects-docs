---
id: module-services-public
cluster: novus-os
category: modules-modules-services
order: 20
status: active
version: 1.2.0
title: Сервіси, ігрові сервери Docker, вузли та мережеві канали — публічне резюме
description: "Основний модуль оркестрації робочих навантажень, що керує ігровими серверами Docker і сервісними застосунками, спареними вузлами `novus-agent` (реєстрація, стан, життєвий цикл ОС, перевірка релізів GitHub і `Up..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/public.en.md
managed_by: sync_private_docs
---
# Сервіси, ігрові сервери Docker, вузли та мережеві канали

- **ID модуля:** `services`
- **Статус:** Активний (Go Control-Plane · API `matrices` відкладено до v1.1)
- **Версія:** `1.2.0` (реєстр: `1.0.0`)
- **Режим рантайму:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 101 шлях (104 операції)

## Резюме

Основний модуль оркестрації робочих навантажень, що керує ігровими серверами Docker і сервісними застосунками, спареними вузлами `novus-agent` (реєстрація, стан, життєвий цикл ОС, перевірка релізів GitHub і `UpdateAgent`), пулами/аліасами мережевих каналів, інтеграціями Steam GSLT/Workshop, підписаним реєстром модулів, Preserving Reinstall, міжвузловим перенесенням (вимкнено за замовчуванням) і точками монтування сховища. Примітка: **Редактор матриць** (`/matrices`, `/api/matrices*`) відкладено до v1.1.

## Можливості

- Життєвий цикл вузлів (`/api/nodes/{node_id}/*`, 20 шляхів): стан, телеметрія, оновлення/знімки ОС, Ubuntu Pro, мережеві квоти, перевірка релізів GitHub і `UpdateAgent`.
- Життєвий цикл екземплярів (`/api/instances/*`, 46 шляхів): виявлення, створення/розгортання, керування живленням, розклади живлення, прийняття (adopt), перезбірка образу (rebuild-image), статистика, потік подій у реальному часі, Preserving Reinstall, міжвузлове перенесення та клієнтські подання (`/api/client/servers*`, 9 шляхів).
- Пул мережевих каналів (`/api/network-channels/*`, 11 шляхів): список, зведення за вузлами, створення, пакетне створення, призначення, відв'язка, зміна основного/резервного, масове вивільнення, попередній перегляд розподілу.
- Інструментарій ігрових серверів Steam (`/api/steam/*`, 6 шляхів), точки монтування сховища (`/api/mounts*`, 4 шляхи) і підписаний реєстр модулів (`/api/registry/*`, 5 шляхів).

## Поточні обмеження та застереження

- Чотиристороння розбіжність версій: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (наявний підписаний `.sig.json`).
- Редактор матриць (`src/Frontend/Matrices/`) відкладено до v1.1 та виключено з `AppShell.vue` і OpenAPI 3.1.
- Дубльовані вкладені компоненти майстра містяться в `src/Frontend/Services/components/components/`, а застарілий PHP-каталог `src/Backend/Services/Runtime/` дублює файли VFS/Scheduler.

## Дозволи

- `platform.instances.read`
- `platform.instances.manage`
- `platform.nodes.read`
- `platform.nodes.manage`
