---
id: module-sgc-nova-public
cluster: novus-os
category: modules-modules-sgc-nova
order: 20
status: transitional
version: 1.1.1
title: "Асистент SGC N.O.V.A — Публічний огляд"
description: "Необов’язковий проксі-віджет ШІ-асистента, що пересилає запити чату оператора через HTTPS-клієнт із захистом від SSRF на налаштовану зовнішню кінцеву точку (`ai.nova_endpoint` / `ai.nova_api_..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/public.en.md
managed_by: sync_private_docs
---
# Асистент SGC N.O.V.A

- **ID модуля:** `sgc-nova`
- **Статус:** Перехідний (активний Go HTTPS-проксі · застарілі PHP-прошарки не працюють)
- **Версія:** `1.1.1` (у реєстрі: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 2 шляхи (2 операції)

## Короткий опис

Необов’язковий проксі-віджет ШІ-асистента, що пересилає запити чату оператора через HTTPS-клієнт із захистом від SSRF на налаштовану зовнішню кінцеву точку (`ai.nova_endpoint` / `ai.nova_api_key`). Якщо конфігурація відсутня, безпечно завершується помилкою `503 nova_not_configured` (fail-closed). Застарілі PHP-файли в `src/Backend/Modules/Nova/` містять неробочі прошарки із самопідключенням (self-require), а маршрут `/api/v1/copilot/chat` відсутній у Go.

## Можливості

- Пересилання повідомлень чату автентифікованого оператора на налаштовану зовнішню кінцеву точку HTTPS ШІ через `POST /api/v1/ai/nova/chat` або `/api/v1/ai/nova/gateway/chat`.
- Підтримка необов’язкових параметрів інтеграції `GEMINI_API_KEY` / `OPENAI_API_KEY`, які зберігаються в зашифрованому вигляді.
- Маршрут `/api/v1/copilot/chat` (оголошений у застарілому `Copilot/Routes/api.php`) **не реалізовано** в Go.

## Поточні обмеження та зауваження

- Перехідний стан: 3 неробочі PHP-прошарки із самопідключенням у `src/Backend/Modules/Nova/`, дубльований `NovaWidget.vue` (`Copilot/` та `Nova/`).
- Розходження версій: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`) та `releases/sgc-nova/1.1.1/` (присутній підписаний `.sig.json`; осиротілий каталог `1.0.1/` видалено).
- У дозволах використовується синтаксис із двокрапками (`ai:chat:invoke`, `docs:catalog:read`).

## Дозволи

- `ai:chat:invoke`
- `docs:catalog:read`
