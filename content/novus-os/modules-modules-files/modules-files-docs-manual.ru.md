---
id: module-files-manual
cluster: novus-os
category: modules-modules-files
order: 40
status: active
version: 1.1.0
title: "Файлы и файловый менеджер VFS — Руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля files."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/manual.md
managed_by: sync_private_docs
---
# Файлы и файловый менеджер VFS — Руководство пользователя и оператора

> **Статус:** Активен (Go control-plane) · **ID модуля:** `files` · **Версия:** `1.1.0`

## 1. Обзор

Браузерный менеджер виртуальной файловой системы (VFS), редактор кода Monaco, возобновляемая загрузка файлов по частям (chunked uploads), опциональная прямая потоковая загрузка по HTTPS в `novus-agent`, сжатие и распаковка архивов с ограничениями безопасности, доступ к ContainerFS, восстановление прав доступа через файловые шлюзы и просмотр удаленного облачного хранилища.

## 2. Необходимые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.vfs.read`
- `platform.vfs.write`
- `platform.vfs.root` (`admin`, `global_admin`, `system_admin`; критическое)

> **Примечание о начальном заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных разрешений**, пока администратор явно не назначит права `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.files.read`
- `platform.files.write`

Чувствительные операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. **Выбор узла и области:** Откройте **Resources -> Files**, выберите целевой узел на верхней панели и перейдите в том нужного экземпляра/сайта (или смонтированный корень облачного хранилища).
2. **Редактирование конфигурационных файлов:** Нажмите на любой текстовый или конфигурационный файл, чтобы открыть его в редакторе Monaco (`CodeEditorModal.vue`), внесите изменения и сохраните атомарно.
3. **Загрузка больших файлов:** Для многогигабайтных архивов используйте почастную загрузку (либо включите `NOVUS_AGENT_UPLOAD_*` для прямой потоковой передачи HTTP/2 из браузера в агент).
4. **Восстановление владельца и прав:** Если контейнер или сайт PHP-FPM сообщает об ошибках доступа после загрузки, запустите **Fix Permissions** (`/api/file-gateways/fix-permissions`).
5. **Альтернативный доступ по SFTP:** Подключитесь к порту `2022` на узле с авторизованными учетными данными экземпляра (примечание: порт `:2022` поддерживает **только SFTP** — оболочка SSH и `exec` отключены).

## 4. Переменные окружения и управление средой выполнения

- `NOVUS_AGENT_VFS_POLICY_MODE` (по умолчанию `scoped_runtime`)
- `NOVUS_AGENT_UPLOAD_HTTPS_URL`
- `NOVUS_PANEL_UPLOAD_AGENT_ID`
- `NOVUS_AGENT_UPLOAD_*` (4 переменные на агенте)

## 5. Активные конечные точки Control-Plane (32 пути)

Полные схемы запросов/ответов и определения компонентов приведены в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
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

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| `upload_https_listener_config_incomplete` | Задайте все четыре переменные `NOVUS_AGENT_UPLOAD_*` на `novus-agent` либо снимите все четыре, чтобы отключить прямую загрузку. |
| `upload_tls_key_permissions_insecure` | Выполните `chmod 0600 <NOVUS_AGENT_UPLOAD_TLS_KEY>` на хосте агента и перезапустите `novus-agent`. |
| Ошибка отказа в доступе к пути / выхода за пределы символической ссылки | Ожидаемое поведение в режиме `scoped_runtime` при обращении к путям вне `/var/lib/novus/volumes/{games,service,web}` или при переходе по символическим ссылкам. |
| Распаковка архива отклонена | Архив превысил лимиты безопасности (`512 MiB` для архива, `10,000` записей, `1 GiB` на один файл или `4 GiB` общего распакованного объема). |

## 7. Известные ограничения

- В релизном архиве `releases/files/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` по-прежнему указана версия `1.0.0`.
- gRPC-сервис `NovusFileSystem` в `agent-core` реализует только `ReadFileStream` (1/6 RPC); активные файловые операции на Go используют `NovusRuntimeSurface.Vfs*`.
- Часть устаревших PHP-сервисов продублирована внутри `modules/services/src/Backend/Services/Runtime/`.

## 8. Связанные руководства

- `panel-core/docs/user/resources-workflows.md`
- `agent-core/docs/VFS.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
