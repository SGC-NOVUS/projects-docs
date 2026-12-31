---
id: agent-core-docs-index
cluster: novus-os
category: agent-core-agent-core-general
order: 10
status: active
version: 0.8.1-dev
title: "Документація NOVUS Agent-Core"
description: "Покажчик документації для операторів, адміністраторів, фахівців із безпеки, розробників та довідкових матеріалів щодо novus-agent v0.8.1-dev."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/README.md
managed_by: sync_private_docs
---
# Документація NOVUS Agent-Core

**Версія:** `0.8.1-dev` · **Гілка:** `GO` · **Директива Go:** `1.26.0` (CI релізу збирає на Go `1.27.5`)

Цей каталог є єдиним джерелом істини англійською мовою для `novus-agent` — демона Data-Plane у NOVUS-OS. У всіх прикладах використано нейтральні домени-заглушки (`panel.domain.com`, `node1.domain.com`, `id.domain.com`).

## Початок роботи за ролями

| Роль | Рекомендований маршрут читання |
| --- | --- |
| **Адміністратор вузлів / системи** | [Початок роботи](getting-started/README.md) → [Розгортання](DEPLOYMENT.md) → [Сполучення](PAIRING.md) → [Конфігурація](CONFIGURATION.md) → [Усунення несправностей](TROUBLESHOOTING.md) |
| **Оператор панелі** | [Матриця можливостей](CAPABILITIES_MATRIX.md) → [VFS](VFS.md) → [Nginx і мережа](NGINX_AND_NETWORK.md) → [Регламент відновлення мережі гостьових систем](NETWORK_GUEST_REMEDIATION_RUNBOOK.md) |
| **Аудитор безпеки** | [Безпека](SECURITY.md) → [Сполучення](PAIRING.md) → [VFS](VFS.md) → [ADR](adr/README.md) |
| **Розробник модулів / інтеграцій** | [Архітектура](ARCHITECTURE.md) → [API та транспорт](API.md) → [Довідник RPC gRPC та інтентів](REFERENCE_RPC_AND_INTENTS.md) |

## Перелік документів

### Публічні посібники та довідники

- **[Початок роботи](getting-started/README.md)** — Швидкий шлях від Linux-хоста до сполученого `novus-agent`.
- **[Архітектура](ARCHITECTURE.md)** — Бінарники, команди CLI, 8 модулів `internal/modules/*`, `pkg/*`, транспортні слухачі, systemd `sd_notify`.
- **[Довідник із конфігурації](CONFIGURATION.md)** — Повний довідник змінних середовища в `config.go`, `runtime_surface`, `license.go`, ACME, `cloudvfs` та `novus-grpc-probe`, а також файли політик JSON і застарілі псевдоніми.
- **[Довідник RPC gRPC і підписаних інтентів](REFERENCE_RPC_AND_INTENTS.md)** — Витягнута з вихідного коду таблиця всіх 5 сервісів gRPC (143 RPC) і підписаних методів `ExecuteWebsiteIntent`.
- **[Контракт API та транспорту](API.md)** — Правила автентифікації та підпису HMAC, заголовки метаданих, консоль WebSocket, HTTP-перевірки середовища виконання, завантаження VFS через HTTPS, Unix IPC, SFTP, `panel_command_worker` і коди помилок.
- **[Матриця можливостей і типових значень](CAPABILITIES_MATRIX.md)** — Точний типовий стан кожного прапорця функцій, операцій у режимі попереднього перегляду та нереалізованих заглушок.
- **[Розгортання та оновлення](DEPLOYMENT.md)** — Встановлення з перевіркою контрольних сум, юніт systemd `Type=notify`/`WatchdogSec=30`, профілі ресурсів, порти, передумови, резервні копії та відкат `UpdateAgent`.
- **[Сполучення](PAIRING.md)** — Генерування токенів, перевірки статусу лише для читання, зашифрований `agent.yaml`, ротація секретів і відв'язка вузла.
- **[VFS і файлова система контейнерів](VFS.md)** — Режими `scoped_runtime` та `host_admin`, захист від символічних посилань, ліміти завантаження й розпакування, виділене потокове завантаження через HTTPS.
- **[Керування Nginx і мережею](NGINX_AND_NETWORK.md)** — 24 пресети, 4 шаблони, захист від конфліктів (`conflicts.go`), сторожовий таймер PHP-FPM, автопродовження ACME та цикли WAN-трафіку.
- **[Безпека](SECURITY.md)** — TLS 1.3 / mTLS, HMAC-SHA256, Replay Guard, обмеження частоти запитів, журнал аудиту, перевірка ліцензії та обмеження SFTP.
- **[Усунення несправностей](TROUBLESHOOTING.md)** — `novus-grpc-probe`, розбір журналів і вирішення типових збоїв часу виконання.
- **[Регламент відновлення мережі гостьових систем](NETWORK_GUEST_REMEDIATION_RUNBOOK.md)** — Процес відновлення гостьової мережі в режимі лише попереднього перегляду.

### Записи про архітектурні рішення

- **[Покажчик ADR](adr/README.md)** — Ключові архітектурні рішення (`0001`–`0003`).

### Комерційні та оглядові матеріали

- **[Короткий огляд ресурсів агента](AGENT_FOOTPRINT_ONE_PAGER.md)** — Зведення споживання ресурсів.
- **[Пітч-блок для хостинг-провайдерів](HOSTING_PROVIDER_PITCH_BLOCK.md)** — Стислий опис для хостинг-партнерів.

### Внутрішні інженерні записи (виключені з публічного експорту)

Внутрішні аудити команди, історичні плани та знімки стану зберігаються в `docs/dev/` (індексовані в `docs/dev/README.md`) і виключені з публікації в `projects-docs`.
