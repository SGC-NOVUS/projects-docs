---
id: module-services-public
cluster: novus-os
category: modules-modules-services
order: 20
status: active
version: 1.2.0
title: Сервисы, игровые серверы Docker, узлы и сетевые каналы — публичное резюме
description: "Основной модуль оркестрации рабочих нагрузок, управляющий игровыми серверами Docker и сервисными приложениями, спаренными узлами `novus-agent` (регистрация, состояние, жизненный цикл ОС, проверка релизов GitHub и `Up..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/public.en.md
managed_by: sync_private_docs
---
# Сервисы, игровые серверы Docker, узлы и сетевые каналы

- **ID модуля:** `services`
- **Статус:** Активен (Go Control-Plane · API `matrices` отложен до v1.1)
- **Версия:** `1.2.0` (реестр: `1.0.0`)
- **Режим рантайма:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 101 путь (104 операции)

## Резюме

Основной модуль оркестрации рабочих нагрузок, управляющий игровыми серверами Docker и сервисными приложениями, спаренными узлами `novus-agent` (регистрация, состояние, жизненный цикл ОС, проверка релизов GitHub и `UpdateAgent`), пулами/алиасами сетевых каналов, интеграциями Steam GSLT/Workshop, подписанным реестром модулей, Preserving Reinstall, межузловым переносом (отключён по умолчанию) и точками монтирования хранилища. Примечание: **Редактор матриц** (`/matrices`, `/api/matrices*`) отложен до v1.1.

## Возможности

- Жизненный цикл узлов (`/api/nodes/{node_id}/*`, 20 путей): состояние, телеметрия, обновления/снимки ОС, Ubuntu Pro, сетевые квоты, проверка релизов GitHub и `UpdateAgent`.
- Жизненный цикл экземпляров (`/api/instances/*`, 46 путей): обнаружение, создание/развёртывание, управление питанием, расписания питания, принятие (adopt), пересборка образа (rebuild-image), статистика, поток событий в реальном времени, Preserving Reinstall, межузловой перенос и клиентские представления (`/api/client/servers*`, 9 путей).
- Пул сетевых каналов (`/api/network-channels/*`, 11 путей): список, сводка по узлам, создание, пакетное создание, назначение, отвязка, смена основного/резервного, массовое освобождение, предпросмотр распределения.
- Инструментарий игровых серверов Steam (`/api/steam/*`, 6 путей), точки монтирования хранилища (`/api/mounts*`, 4 пути) и подписанный реестр модулей (`/api/registry/*`, 5 путей).

## Текущие ограничения и оговорки

- Четырёхстороннее расхождение версий: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (присутствует подписанный `.sig.json`).
- Редактор матриц (`src/Frontend/Matrices/`) отложен до v1.1 и исключён из `AppShell.vue` и OpenAPI 3.1.
- Дублирующиеся вложенные компоненты мастера находятся в `src/Frontend/Services/components/components/`, а устаревший PHP-каталог `src/Backend/Services/Runtime/` дублирует файлы VFS/Scheduler.

## Разрешения

- `platform.instances.read`
- `platform.instances.manage`
- `platform.nodes.read`
- `platform.nodes.manage`
