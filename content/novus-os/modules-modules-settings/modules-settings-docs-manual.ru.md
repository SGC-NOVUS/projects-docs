---
id: module-settings-manual
cluster: novus-os
category: modules-modules-settings
order: 40
status: active
version: 1.1.0
title: Настройки платформы, брендинг, номенклатура и интеграции — руководство пользователя и оператора
description: 'Права доступа, пошаговые рабочие процессы эксплуатации, переменные конфигурации и устранение неполадок для модуля settings.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/manual.md
managed_by: sync_private_docs
---
# Настройки платформы, брендинг, номенклатура и интеграции — руководство пользователя и оператора

> **Статус:** Активен (Go Control-Plane · `matrices` отложено до v1.1) · **ID модуля:** `settings` · **Версия:** `1.1.0`

## 1. Обзор

Центральный модуль конфигурации Control-Plane, охватывающий основные настройки, брендинг и темы (`branding-assets/{slot}`), каноническую номенклатуру ID (`NID`, `NOD`, `NGP`, `SVC`, `WEB`, `TRX`, `TCK`, `AUD` и др. на базе монотонных общих/индивидуальных счетчиков PostgreSQL 18), хранилище интеграций (Cloudflare, SMTP, Telegram, AI), вебхуки и справочные опции.

## 2. Необходимые права доступа и сопоставление ролей

### Активные права среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.settings.manage`
- `platform.api_token.reveal` (критическое)

> **Примечание о начальном заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает дополнительных прямых прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.settings.read`
- `platform.settings.manage`

Чувствительные изменяющие запросы могут возвращать HTTP **`423 step_up_required`**, запрашивая свежее подтверждение TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс эксплуатации

1. **Настройка брендинга:** Откройте **Администрирование -> Настройки -> Внешний вид**, задайте название платформы, загрузите логотип (`<= 3 MiB`) и переключите светлую/темную тему по умолчанию.
2. **Осторожная настройка номенклатуры:** Откройте **Настройки -> Номенклатура**. Переключайте отдельные последовательности только при необходимости нестандартного префикса/ширины/шага; помните, что счетчики строго монотонны и не могут уменьшаться.
3. **Настройка SMTP и интеграций:** Укажите учетные данные почтового шлюза, используя корпоративные ящики (например, `security@domain.com`, `notify@domain.com`), и выполните проверку работоспособности.
4. **Настройка SSO:** Перейдите на вкладку «Аутентификация/SSO» (документировано в `novus-id` и `panel-core/docs/operators/sso-and-novus-id.md`).

## 4. Переменные окружения и элементы управления средой выполнения

- `CLOUDFLARE_API_TOKEN`
- `TELEGRAM_BOT_TOKEN`
- `GEMINI_API_KEY`
- `OPENAI_API_KEY`
- `NOVUS_PANEL_ENV_FILE`

## 5. Активные конечные точки Control-Plane (40 путей)

Полные схемы запросов/ответов и определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/branding` | GET /api/branding |
| `POST` | `/api/branding/clear` | POST /api/branding/clear |
| `POST` | `/api/branding/panel-name` | POST /api/branding/panel-name |
| `POST` | `/api/branding/theme` | POST /api/branding/theme |
| `POST` | `/api/branding/title-template` | POST /api/branding/title-template |
| `POST` | `/api/branding/upload` | POST /api/branding/upload |
| `GET` | `/api/instances/next-id` | GET /api/instances/next-id |
| `GET` | `/api/integrations/cards` | GET /api/integrations/cards |
| `GET` | `/api/integrations/health` | GET /api/integrations/health |
| `GET` | `/api/integrations/master-key` | GET /api/integrations/master-key |
| `POST` | `/api/integrations/master-key/ack` | POST /api/integrations/master-key/ack |
| `GET` | `/api/integrations/modules/registry/status` | GET /api/integrations/modules/registry/status |
| `POST` | `/api/integrations/modules/registry/sync` | POST /api/integrations/modules/registry/sync |
| `POST` | `/api/integrations/save` | POST /api/integrations/save |
| `POST` | `/api/integrations/test` | POST /api/integrations/test |
| `GET` | `/api/nomenclature` | GET /api/nomenclature |
| `POST` | `/api/nomenclature/batch` | POST /api/nomenclature/batch |
| `POST` | `/api/nomenclature/preview` | POST /api/nomenclature/preview |
| `POST` | `/api/nomenclature/reset` | POST /api/nomenclature/reset |
| `POST` | `/api/nomenclature/update` | POST /api/nomenclature/update |
| `GET` | `/api/ref-options` | GET /api/ref-options |
| `GET` | `/api/settings/categories` | GET /api/settings/categories |
| `POST` | `/api/settings/delete` | POST /api/settings/delete |
| `POST` | `/api/settings/export` | POST /api/settings/export |
| `POST` | `/api/settings/import` | POST /api/settings/import |
| `GET` | `/api/settings/list` | GET /api/settings/list |
| `GET` | `/api/settings/nomenclature` | GET /api/settings/nomenclature |
| `POST` | `/api/settings/nomenclature/batch` | POST /api/settings/nomenclature/batch |
| `POST` | `/api/settings/nomenclature/preview` | POST /api/settings/nomenclature/preview |
| `POST` | `/api/settings/nomenclature/reset` | POST /api/settings/nomenclature/reset |
| `POST` | `/api/settings/nomenclature/update` | POST /api/settings/nomenclature/update |
| `POST` | `/api/settings/reveal` | POST /api/settings/reveal |
| `POST` | `/api/settings/set` | POST /api/settings/set |
| `GET` | `/api/webhooks` | GET /api/webhooks |
| `POST` | `/api/webhooks/create` | POST /api/webhooks/create |
| `POST` | `/api/webhooks/delete` | POST /api/webhooks/delete |
| `GET` | `/api/webhooks/get` | GET /api/webhooks/get |
| `POST` | `/api/webhooks/test` | POST /api/webhooks/test |
| `POST` | `/api/webhooks/update` | POST /api/webhooks/update |
| `GET` | `/branding-assets/{slot}` | Получить изображение брендинга Go |

## 6. Устранение неполадок

| Симптом / ошибка | Решение |
| --- | --- |
| `409 counter_value_would_repeat_id` | Попытка уменьшить счетчик номенклатуры ниже уже выданного значения. Установите значение >= текущего верхнего порога. |
| Загрузка логотипа возвращает 413 | Убедитесь, что загружаемое изображение брендинга не превышает ограничение Nginx `3 MiB` на `/api/branding/upload`. |
| Несоответствие темы после ручного редактирования БД | `themes.css` сопоставляет псевдонимы `neon_blue`/`neon-blue` и `midnight`/`nebula`; убедитесь, что `active_theme` содержит только `[a-z0-9_-]`. |

## 7. Известные ограничения

- В архиве релиза `releases/settings/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` по-прежнему указана версия `1.0.0`.
- Маршруты `/api/matrices*` из устаревшего `api_settings.php` отложены до v1.1 (`0` путей OpenAPI).

## 8. Связанные руководства

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/frontend-and-i18n.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
