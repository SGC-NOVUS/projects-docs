---
id: module-sgc-nova-manual
cluster: novus-os
category: modules-modules-sgc-nova
order: 40
status: transitional
version: 1.1.1
title: Ассистент SGC N.O.V.A — руководство пользователя и оператора
description: Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение
  неполадок для модуля sgc-nova.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/manual.md
managed_by: sync_private_docs
---
# Ассистент SGC N.O.V.A — руководство пользователя и оператора

> **Статус:** Переходный (активный HTTPS-прокси Go · устаревшие PHP-заглушки сломаны) · **ID модуля:** `sgc-nova` · **Версия:** `1.1.1`

## 1. Обзор

Опциональный прокси виджета ИИ-ассистента, пересылающий запросы чата оператора через защищённый от SSRF HTTPS-клиент на настроенную внешнюю конечную точку (`ai.nova_endpoint` / `ai.nova_api_key`). При отсутствии конфигурации безопасно завершается с ошибкой `503 nova_not_configured` (fail-closed). Устаревшие PHP-файлы в `src/Backend/Modules/Nova/` содержат сломанные прослойки самоподключения (self-require shims), а маршрут `/api/v1/copilot/chat` в Go отсутствует.

## 2. Требуемые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- Аутентифицированная сессия (конечная точка ограничена настройками `ai.nova_endpoint` / `ai.nova_api_key`; строки `ai:chat:invoke` и `docs:catalog:read` взяты из устаревшего манифеста и не добавляются миграцией `0014`)

> **Примечание о заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает никаких прямых дополнительных прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `ai:chat:invoke`
- `docs:catalog:read`

Чувствительные операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая свежую проверку TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. **Настройте конечную точку и ключ ИИ:** В разделе **Администрирование -> Настройки -> Интеграции** задайте `ai.nova_endpoint` (публичный HTTPS URL) и `ai.nova_api_key`.
2. **Проверьте вызов:** Отправьте аутентифицированный запрос `POST /api/v1/ai/nova/chat` и проверьте JSON-ответ (или убедитесь в fail-closed ответе `503`, когда модуль намеренно отключён).
3. **Избегайте устаревших PHP-путей:** Не вызывайте PHP-прослойки из `Modules/Nova/` напрямую.

## 4. Переменные окружения и элементы управления временем выполнения

- `GEMINI_API_KEY`
- `GEMINI_MODEL`
- `OPENAI_API_KEY`
- `OPENAI_BASE_URL`
- `OPENAI_MODEL`

## 5. Активные конечные точки Control-Plane (2 пути)

Полные схемы запросов и ответов, а также определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `POST` | `/api/v1/ai/nova/chat` | POST /api/v1/ai/nova/chat |
| `POST` | `/api/v1/ai/nova/gateway/chat` | POST /api/v1/ai/nova/gateway/chat |

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| `503 nova_not_configured` | Ожидаемый fail-closed ответ, когда `ai.nova_endpoint` или `ai.nova_api_key` не настроены в разделе настроек/интеграций. |
| 404 на `/api/v1/copilot/chat` | Устаревшее имя маршрута не перенесено в Go; используйте `/api/v1/ai/nova/chat`. |
| Отклонение SSRF | `ai.nova_endpoint` должен быть корректным HTTPS URL и не может указывать на приватные или loopback IP-диапазоны. |

## 7. Известные ограничения

- Переходное состояние: 3 сломанные PHP-прослойки self-require в `src/Backend/Modules/Nova/`, дублирующийся `NovaWidget.vue` (`Copilot/` и `Nova/`).
- Расхождение версий: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`) и `releases/sgc-nova/1.1.1/` (подпись `.sig.json` присутствует; устаревший каталог `1.0.1/` удалён).
- Разрешения используют синтаксис с двоеточием (`ai:chat:invoke`, `docs:catalog:read`).

## 8. Связанные руководства

- `panel-core/docs/knowledge-base/known-limitations.md`
