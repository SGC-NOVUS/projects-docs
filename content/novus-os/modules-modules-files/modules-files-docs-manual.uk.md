---
id: module-files-manual
cluster: novus-os
category: modules-modules-files
order: 40
status: active
version: 1.1.0
title: "Файли та файловий менеджер VFS — Посібник користувача та оператора"
description: "Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля files."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/manual.md
managed_by: sync_private_docs
---
# Файли та файловий менеджер VFS — Посібник користувача та оператора

> **Статус:** Активний (Go control-plane) · **ID модуля:** `files` · **Версія:** `1.1.0`

## 1. Огляд

Браузерний менеджер віртуальної файлової системи (VFS), редактор коду Monaco, відновлюване завантаження файлів частинами (chunked uploads), необов’язкове пряме потокове завантаження через HTTPS у `novus-agent`, стиснення та розпакування архівів з обмеженнями безпеки, доступ до ContainerFS, відновлення прав доступу через файлові шлюзи та перегляд віддаленого хмарного сховища.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.vfs.read`
- `platform.vfs.write`
- `platform.vfs.root` (`admin`, `global_admin`, `system_admin`; критичне)

> **Примітка про початкове заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових дозволів**, доки адміністратор явно не призначить права `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.files.read`
- `platform.files.write`

Чутливі операції зміни можуть повертати HTTP **`423 step_up_required`**, запитуючи повторну перевірку TOTP MFA перед новою спробою.

## 3. Покроковий робочий процес

1. **Вибір вузла й області:** Відкрийте **Resources -> Files**, виберіть цільовий вузол на верхній панелі та перейдіть до тому потрібного екземпляра/сайту (або змонтованого кореня хмарного сховища).
2. **Редагування конфігураційних файлів:** Натисніть на будь-який текстовий або конфігураційний файл, щоб відкрити його в редакторі Monaco (`CodeEditorModal.vue`), внесіть зміни й збережіть атомарно.
3. **Завантаження великих файлів:** Для багатогігабайтних архівів використовуйте завантаження частинами (або ввімкніть `NOVUS_AGENT_UPLOAD_*` для прямого потокового передавання HTTP/2 із браузера в агент).
4. **Виправлення власника та прав:** Якщо контейнер або сайт PHP-FPM повідомляє про помилки доступу після завантаження, запустіть **Fix Permissions** (`/api/file-gateways/fix-permissions`).
5. **Альтернативний доступ через SFTP:** Підключіться до порту `2022` на вузлі з авторизованими обліковими даними екземпляра (примітка: порт `:2022` підтримує **лише SFTP** — оболонка SSH та `exec` вимкнені).

## 4. Змінні середовища та керування середовищем виконання

- `NOVUS_AGENT_VFS_POLICY_MODE` (за замовчуванням `scoped_runtime`)
- `NOVUS_AGENT_UPLOAD_HTTPS_URL`
- `NOVUS_PANEL_UPLOAD_AGENT_ID`
- `NOVUS_AGENT_UPLOAD_*` (4 змінні на агенті)

## 5. Активні кінцеві точки Control-Plane (32 шляхи)

Повні схеми запитів/відповідей і визначення компонентів наведено в [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `POST` | `/api/container-fs/delete` | POST /api/container-fs/delete |
| `GET` | `/api/container-fs/list` | GET /api/container-fs/list |
| `POST` | `/api/container-fs/mkdir` | POST /api/container-fs/mkdir |
| `GET` | `/api/container-fs/read` | GET /api/container-fs/read |
| `POST` | `/api/container-fs/rename` | POST /api/container-fs/rename |
| `POST` | `/api/container-fs/write` | POST /api/container-fs/write |
| `POST` | `/api/file-gateways/fix-permissions` | POST /api/file-gateways/fix-permissions |
| `GET` | `/api/file-gateways/list` | GET /api/file-gateways/list |
| `GET` | `/api/file-gateways/options` | GET /api/file-gateways/options |
| `POST` | `/api/file-gateways/save` | POST /api/file-gateways/save |
| `POST` | `/api/vfs/chmod` | POST /api/vfs/chmod |
| `POST` | `/api/vfs/cloud/delete` | POST /api/vfs/cloud/delete |
| `GET` | `/api/vfs/cloud/list` | GET /api/vfs/cloud/list |
| `POST` | `/api/vfs/cloud/mkdir` | POST /api/vfs/cloud/mkdir |
| `POST` | `/api/vfs/cloud/sha256` | POST /api/vfs/cloud/sha256 |
| `GET` | `/api/vfs/cloud/storages` | GET /api/vfs/cloud/storages |
| `GET` | `/api/vfs/cloud/stream` | GET /api/vfs/cloud/stream |
| `POST` | `/api/vfs/compress` | POST /api/vfs/compress |
| `POST` | `/api/vfs/copy` | POST /api/vfs/copy |
| `POST` | `/api/vfs/delete` | POST /api/vfs/delete |
| `GET` | `/api/vfs/download` | GET /api/vfs/download |
| `POST` | `/api/vfs/extract` | POST /api/vfs/extract |
| `GET` | `/api/vfs/list` | GET /api/vfs/list |
| `POST` | `/api/vfs/mkdir` | POST /api/vfs/mkdir |
| `POST` | `/api/vfs/move` | POST /api/vfs/move |
| `GET` | `/api/vfs/read` | GET /api/vfs/read |
| `GET` | `/api/vfs/stat` | GET /api/vfs/stat |
| `POST` | `/api/vfs/upload-ticket` | POST /api/vfs/upload-ticket |
| `POST` | `/api/vfs/upload/chunk` | POST /api/vfs/upload/chunk |
| `POST` | `/api/vfs/upload/finalize` | POST /api/vfs/upload/finalize |
| `POST` | `/api/vfs/upload/init` | POST /api/vfs/upload/init |
| `POST` | `/api/vfs/write` | POST /api/vfs/write |

## 6. Усунення несправностей

| Симптом / Помилка | Вирішення |
| --- | --- |
| `upload_https_listener_config_incomplete` | Задайте всі чотири змінні `NOVUS_AGENT_UPLOAD_*` на `novus-agent` або приберіть усі чотири, щоб вимкнути пряме завантаження. |
| `upload_tls_key_permissions_insecure` | Виконайте `chmod 0600 <NOVUS_AGENT_UPLOAD_TLS_KEY>` на хості агента та перезапустіть `novus-agent`. |
| Помилка відмови в доступі до шляху / виходу за межі символічного посилання | Очікувана поведінка в режимі `scoped_runtime` під час звернення до шляхів поза `/var/lib/novus/volumes/{games,service,web}` або під час переходу за символічними посиланнями. |
| Розпакування архіву відхилено | Архів перевищив обмеження безпеки (`512 MiB` для архіву, `10,000` записів, `1 GiB` на один файл або `4 GiB` загального розпакованого обсягу). |

## 7. Відомі обмеження

- У релізному архіві `releases/files/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі зазначена версія `1.0.0`.
- gRPC-сервіс `NovusFileSystem` в `agent-core` реалізує лише `ReadFileStream` (1/6 RPC); активні файлові операції на Go використовують `NovusRuntimeSurface.Vfs*`.
- Частина застарілих PHP-сервісів продубльована всередині `modules/services/src/Backend/Services/Runtime/`.

## 8. Пов’язані посібники

- `panel-core/docs/user/resources-workflows.md`
- `agent-core/docs/VFS.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
