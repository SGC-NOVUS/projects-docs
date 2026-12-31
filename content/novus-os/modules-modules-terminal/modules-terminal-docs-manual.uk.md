---
id: module-terminal-manual
cluster: novus-os
category: modules-modules-terminal
order: 40
status: active
version: 1.0.0
title: Термінал PTY і переглядач логів — посібник користувача та оператора
description: Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля terminal.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/manual.md
managed_by: sync_private_docs
---
# Термінал PTY і переглядач логів — посібник користувача та оператора

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `terminal` · **Версія:** `1.0.0`

## 1. Огляд

Надає інтерактивні браузерні сеанси термінала PTY з доступом за тікетами (`xterm` + аддон WebGL поверх WebSocket `GET /ws/instances/{nid}/pty`), що ретранслюються через `novus-panel` до `novus-agent` (`NovusAgent.PtyStream`), а також структурований перегляд/відстеження файлів логів (`/api/terminal/{files,tail,since}`).

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи Go-рантайму (міграції `panel-core` `0014`, `0029`, `0042`)

- `instance.console` (для PTY екземпляра на `/dockers/servers/:id`)
- `platform.terminal.access` (зіставляється разом з `instance.console` із `terminal` у `allowedPanelModules` і `allowedIdentityModules`)

> **Примітка щодо попереднього заповнення ролей:** у `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує жодних додаткових прямих надань прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.terminal.connect`

Чутливі операції зміни можуть повертати HTTP **`423 step_up_required`**, вимагаючи повторної MFA-перевірки TOTP перед повторною спробою.

## 3. Покроковий робочий процес оператора

1. **Відкрийте термінал:** перейдіть до **Адміністрування -> Термінал** (`/terminal`) або натисніть **Консоль** усередині картки будь-якого запущеного екземпляра (потрібен дозвіл `platform.terminal.connect`).
2. **Перевірте сеанс і таймаут:** сеанси автоматично закриваються після простою/розриву з'єднання або закінчення терміну дії тікета; під час перепідключення запросіть новий тікет.
3. **Перегляньте логи:** використовуйте браузер логів (`/api/terminal/files`, `/tail`, `/since`) для перегляду обмежених за розміром логів хоста/екземпляра без запуску повноцінної оболонки.

## 4. Змінні середовища та елементи керування рантаймом

- `NOVUS_PTY_TICKET_SECRET`
- `NOVUS_PTY_ALLOWED_ORIGINS`
- `NOVUS_AGENT_PTY_ALLOWED_SHELLS` *(на агенті)*

## 5. Активні ендпоінти Control-Plane (4 шляхи)

Повні схеми запитів/відповідей і визначення компонентів див. у [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `POST` | `/api/instances/{nid}/pty-ticket` | Випустити одноразовий тікет консолі контейнера |
| `GET` | `/api/terminal/files` | GET /api/terminal/files |
| `GET` | `/api/terminal/since` | GET /api/terminal/since |
| `GET` | `/api/terminal/tail` | GET /api/terminal/tail |

## 6. Усунення несправностей

| Симптом / помилка | Рішення |
| --- | --- |
| WebSocket 403 / Origin відхилено | Переконайтеся, що `NOVUS_PTY_ALLOWED_ORIGINS` відповідає джерелу (origin) вашого браузера (`https://panel.domain.com`). |
| Тікет прострочений / недійсний | Тікети PTY одноразові та короткоживучі; оновіть подання термінала, щоб випустити новий тікет. |
| Виконуваний файл оболонки заборонено | Переконайтеся, що запитувана оболонка вказана в `NOVUS_AGENT_PTY_ALLOWED_SHELLS` на вузлі агента. |

## 7. Відомі застереження

- WebSocket-ендпоінт `GET /ws/instances/{nid}/pty` документується в `panel-core/docs/api/asyncapi.ws.yaml`, а не в REST `openapi_3.1.yaml`.

## 8. Пов'язані посібники

- `panel-core/docs/user/administration.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
- `panel-core/docs/api-reference/grpc_agent_contract.md`
