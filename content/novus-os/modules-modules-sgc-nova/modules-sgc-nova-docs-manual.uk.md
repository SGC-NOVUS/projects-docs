---
id: module-sgc-nova-manual
cluster: novus-os
category: modules-modules-sgc-nova
order: 40
status: transitional
version: 1.1.1
title: Асистент SGC N.O.V.A — посібник користувача та оператора
description: Дозволи, покрокові робочі процеси, змінні конфігурації та усунення
  несправностей для модуля sgc-nova.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/manual.md
managed_by: sync_private_docs
---
# Асистент SGC N.O.V.A — посібник користувача та оператора

> **Статус:** Перехідний (активний HTTPS-проксі Go · застарілі PHP-заглушки зламані) · **ID модуля:** `sgc-nova` · **Версія:** `1.1.1`

## 1. Огляд

Опціональний проксі віджета ШІ-асистента, що пересилає запити чату оператора через захищений від SSRF HTTPS-клієнт на налаштовану зовнішню кінцеву точку (`ai.nova_endpoint` / `ai.nova_api_key`). За відсутності конфігурації безпечно завершується з помилкою `503 nova_not_configured` (fail-closed). Застарілі PHP-файли в `src/Backend/Modules/Nova/` містять зламані прошарки самопідключення (self-require shims), а маршрут `/api/v1/copilot/chat` у Go відсутній.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- Автентифікована сесія (кінцева точка обмежена налаштуваннями `ai.nova_endpoint` / `ai.nova_api_key`; рядки `ai:chat:invoke` і `docs:catalog:read` походять із застарілого маніфесту й не додаються міграцією `0014`)

> **Примітка про заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує жодних прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `ai:chat:invoke`
- `docs:catalog:read`

Чутливі операції зміни можуть повертати HTTP **`423 step_up_required`**, запитуючи свіжу перевірку TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес

1. **Налаштуйте кінцеву точку та ключ ШІ:** У розділі **Адміністрування -> Налаштування -> Інтеграції** задайте `ai.nova_endpoint` (публічний HTTPS URL) і `ai.nova_api_key`.
2. **Перевірте виклик:** Надішліть автентифікований запит `POST /api/v1/ai/nova/chat` і перевірте JSON-відповідь (або переконайтеся у fail-closed відповіді `503`, коли модуль навмисно вимкнено).
3. **Уникайте застарілих PHP-шляхів:** Не викликайте PHP-прошарки з `Modules/Nova/` напряму.

## 4. Змінні середовища та елементи керування часом виконання

- `GEMINI_API_KEY`
- `GEMINI_MODEL`
- `OPENAI_API_KEY`
- `OPENAI_BASE_URL`
- `OPENAI_MODEL`

## 5. Активні кінцеві точки Control-Plane (2 шляхи)

Повні схеми запитів і відповідей, а також визначення компонентів див. у [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `POST` | `/api/v1/ai/nova/chat` | POST /api/v1/ai/nova/chat |
| `POST` | `/api/v1/ai/nova/gateway/chat` | POST /api/v1/ai/nova/gateway/chat |

## 6. Усунення несправностей

| Симптом / Помилка | Рішення |
| --- | --- |
| `503 nova_not_configured` | Очікувана fail-closed відповідь, коли `ai.nova_endpoint` або `ai.nova_api_key` не налаштовано в розділі налаштувань/інтеграцій. |
| 404 на `/api/v1/copilot/chat` | Застаріла назва маршруту не перенесена в Go; використовуйте `/api/v1/ai/nova/chat`. |
| Відхилення SSRF | `ai.nova_endpoint` має бути коректним HTTPS URL і не може вказувати на приватні чи loopback IP-діапазони. |

## 7. Відомі обмеження

- Перехідний стан: 3 зламані PHP-прошарки self-require у `src/Backend/Modules/Nova/`, дубльований `NovaWidget.vue` (`Copilot/` і `Nova/`).
- Розбіжність версій: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`) і `releases/sgc-nova/1.1.1/` (підпис `.sig.json` наявний; застарілий каталог `1.0.1/` видалено).
- Дозволи використовують синтаксис із двокрапкою (`ai:chat:invoke`, `docs:catalog:read`).

## 8. Пов'язані посібники

- `panel-core/docs/knowledge-base/known-limitations.md`
