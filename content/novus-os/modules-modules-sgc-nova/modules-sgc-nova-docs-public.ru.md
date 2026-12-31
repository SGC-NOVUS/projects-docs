---
id: module-sgc-nova-public
cluster: novus-os
category: modules-modules-sgc-nova
order: 20
status: transitional
version: 1.1.1
title: "Ассистент SGC N.O.V.A — Публичный обзор"
description: "Опциональный прокси-виджет ИИ-ассистента, пересылающий запросы чата оператора через HTTPS-клиент с защитой от SSRF на настроенную внешнюю конечную точку (`ai.nova_endpoint` / `ai.nova_api_..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/public.en.md
managed_by: sync_private_docs
---
# Ассистент SGC N.O.V.A

- **ID модуля:** `sgc-nova`
- **Статус:** Переходный (активный Go HTTPS-прокси · устаревшие PHP-прослойки не работают)
- **Версия:** `1.1.1` (в реестре: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 2 пути (2 операции)

## Краткое описание

Опциональный прокси-виджет ИИ-ассистента, пересылающий запросы чата оператора через HTTPS-клиент с защитой от SSRF на настроенную внешнюю конечную точку (`ai.nova_endpoint` / `ai.nova_api_key`). При отсутствии конфигурации завершается безопасно с ошибкой `503 nova_not_configured` (fail-closed). Устаревшие PHP-файлы в `src/Backend/Modules/Nova/` содержат неработающие прослойки с самоподключением (self-require), а маршрут `/api/v1/copilot/chat` отсутствует в Go.

## Возможности

- Пересылка сообщений чата аутентифицированного оператора на настроенную внешнюю конечную точку HTTPS ИИ через `POST /api/v1/ai/nova/chat` или `/api/v1/ai/nova/gateway/chat`.
- Поддержка опциональных параметров интеграции `GEMINI_API_KEY` / `OPENAI_API_KEY`, хранящихся в зашифрованном виде.
- Маршрут `/api/v1/copilot/chat` (объявленный в устаревшем `Copilot/Routes/api.php`) **не реализован** в Go.

## Текущие ограничения и замечания

- Переходное состояние: 3 неработающие PHP-прослойки с самоподключением в `src/Backend/Modules/Nova/`, дублирующийся `NovaWidget.vue` (`Copilot/` и `Nova/`).
- Расхождение версий: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`) и `releases/sgc-nova/1.1.1/` (присутствует подписанный `.sig.json`; осиротевший каталог `1.0.1/` удален).
- В разрешениях используется синтаксис с двоеточиями (`ai:chat:invoke`, `docs:catalog:read`).

## Разрешения

- `ai:chat:invoke`
- `docs:catalog:read`
