---
id: agent-core-docs-index
cluster: novus-os
category: agent-core-agent-core-general
order: 10
status: active
version: 0.8.1-dev
title: "Документация NOVUS Agent-Core"
description: "Указатель документации для операторов, администраторов, специалистов по безопасности, разработчиков и справочных материалов по novus-agent v0.8.1-dev."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/README.md
managed_by: sync_private_docs
---
# Документация NOVUS Agent-Core

**Версия:** `0.8.1-dev` · **Ветка:** `GO` · **Директива Go:** `1.26.0` (CI релиза собирает на Go `1.27.5`)

Этот каталог является единым источником истины на английском языке для `novus-agent` — демона Data-Plane в NOVUS-OS. Во всех примерах используются нейтральные домены-заглушки (`panel.domain.com`, `node1.domain.com`, `id.domain.com`).

## Начало работы по ролям

| Роль | Рекомендуемый маршрут чтения |
| --- | --- |
| **Администратор узлов / системы** | [Начало работы](getting-started/README.md) → [Развёртывание](DEPLOYMENT.md) → [Сопряжение](PAIRING.md) → [Конфигурация](CONFIGURATION.md) → [Устранение неполадок](TROUBLESHOOTING.md) |
| **Оператор панели** | [Матрица возможностей](CAPABILITIES_MATRIX.md) → [VFS](VFS.md) → [Nginx и сеть](NGINX_AND_NETWORK.md) → [Регламент восстановления сети гостевых систем](NETWORK_GUEST_REMEDIATION_RUNBOOK.md) |
| **Аудитор безопасности** | [Безопасность](SECURITY.md) → [Сопряжение](PAIRING.md) → [VFS](VFS.md) → [ADR](adr/README.md) |
| **Разработчик модулей / интеграций** | [Архитектура](ARCHITECTURE.md) → [API и транспорт](API.md) → [Справочник RPC gRPC и интентов](REFERENCE_RPC_AND_INTENTS.md) |

## Перечень документов

### Публичные руководства и справочники

- **[Начало работы](getting-started/README.md)** — Быстрый путь от Linux-хоста до сопряжённого `novus-agent`.
- **[Архитектура](ARCHITECTURE.md)** — Бинарники, команды CLI, 8 модулей `internal/modules/*`, `pkg/*`, транспортные слушатели, systemd `sd_notify`.
- **[Справочник по конфигурации](CONFIGURATION.md)** — Полный справочник переменных окружения в `config.go`, `runtime_surface`, `license.go`, ACME, `cloudvfs` и `novus-grpc-probe`, а также файлы политик JSON и устаревшие псевдонимы.
- **[Справочник RPC gRPC и подписанных интентов](REFERENCE_RPC_AND_INTENTS.md)** — Извлечённая из исходного кода таблица всех 5 сервисов gRPC (143 RPC) и подписанных методов `ExecuteWebsiteIntent`.
- **[Контракт API и транспорта](API.md)** — Правила аутентификации и подписи HMAC, заголовки метаданных, консоль WebSocket, HTTP-проверки среды выполнения, загрузка VFS по HTTPS, Unix IPC, SFTP, `panel_command_worker` и коды ошибок.
- **[Матрица возможностей и значений по умолчанию](CAPABILITIES_MATRIX.md)** — Точное состояние по умолчанию каждого флага функций, операций в режиме предпросмотра и нереализованных заглушек.
- **[Развёртывание и обновления](DEPLOYMENT.md)** — Установка с проверкой контрольных сумм, юнит systemd `Type=notify`/`WatchdogSec=30`, профили ресурсов, порты, предварительные требования, резервные копии и откат `UpdateAgent`.
- **[Сопряжение](PAIRING.md)** — Генерация токенов, проверки статуса только для чтения, зашифрованный `agent.yaml`, ротация секретов и отвязка узла.
- **[VFS и файловая система контейнеров](VFS.md)** — Режимы `scoped_runtime` и `host_admin`, защита от символических ссылок, лимиты загрузки и распаковки, выделенная потоковая загрузка по HTTPS.
- **[Управление Nginx и сетью](NGINX_AND_NETWORK.md)** — 24 пресета, 4 шаблона, защита от конфликтов (`conflicts.go`), сторожевой таймер PHP-FPM, автопродление ACME и циклы WAN-трафика.
- **[Безопасность](SECURITY.md)** — TLS 1.3 / mTLS, HMAC-SHA256, Replay Guard, ограничение частоты запросов, журнал аудита, проверка лицензии и ограничения SFTP.
- **[Устранение неполадок](TROUBLESHOOTING.md)** — `novus-grpc-probe`, разбор журналов и решения типичных сбоев времени выполнения.
- **[Регламент восстановления сети гостевых систем](NETWORK_GUEST_REMEDIATION_RUNBOOK.md)** — Процесс восстановления гостевой сети в режиме только предпросмотра.

### Записи об архитектурных решениях

- **[Указатель ADR](adr/README.md)** — Ключевые архитектурные решения (`0001`–`0003`).

### Коммерческие и обзорные материалы

- **[Краткий обзор ресурсов агента](AGENT_FOOTPRINT_ONE_PAGER.md)** — Сводка потребления ресурсов.
- **[Питч-блок для хостинг-провайдеров](HOSTING_PROVIDER_PITCH_BLOCK.md)** — Краткое описание для хостинг-партнёров.

### Внутренние инженерные записи (исключены из публичного экспорта)

Внутренние аудиты команды, исторические планы и снимки состояния хранятся в `docs/dev/` (индексированы в `docs/dev/README.md`) и исключены из публикации в `projects-docs`.
