---
id: installer-architecture
cluster: novus-os
category: installer-installer-architecture
order: 30
status: active
version: 0.2.4-dev
title: "Архитектура установщика"
description: "Внутреннее устройство novus-installer: жизненный цикл запуска, оркестрация конвейера, гибридное шифрование master.sealed, генерация ECDSA mTLS CA и предварительная привязка агента по UUIDv7."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/ARCHITECTURE.md
managed_by: sync_private_docs
---
# Архитектура установщика

`novus-installer` — это единый статический бинарный файл на Go (`./cmd/installer`) со встроенным веб-интерфейсом (`web/embed.go` → `web/dist/`). Он координирует подготовку хоста, развертывание релиза, миграции базы данных, запечатывание секретов, генерацию внутренней PKI, предварительную привязку локального агента и активацию служб, после чего завершает работу и удаляет сам себя.

## Высокоуровневый жизненный цикл

```mermaid
sequenceDiagram
  actor Admin
  participant Bin as novus-installer
  participant Web as Embedded HTTP/WS Server
  participant Host as Target Linux Host
  participant PG as PostgreSQL 18
  participant Services as novus-id / novus-panel / novus-agent

  Admin->>Bin: sudo ./novus-installer --listen 127.0.0.1:8080
  Bin->>Host: preflight.Run() (1s deadline)
  Bin->>Bin: Generate 16-byte random token (32 hex)
  Bin->>Web: ListenAndServe (plain HTTP, cookie auth)
  Admin->>Web: GET /?token=... (sets HttpOnly cookie)
  Admin->>Web: GET /api/stream (WebSocket PTY + status)
  Admin->>Web: POST /api/setup (SetupRequest JSON)
  Web->>Host: Execute 17 mandatory (+ up to 3 conditional) PTY steps
  Host->>PG: Create roles/DBs + run migrate-postgres.sh
  Host->>Host: Seal master.sealed + generate ECDSA P-256 mTLS CA/certs
  Host->>Services: Start novus-id & novus-panel + retry /api/health (20x)
  Host->>Services: Pre-pair agent.yaml + start novus-agent + seal panel_nodes
  Host->>PG: Insert NID-0000000 (global_admin) + restart novus-panel
  Host->>Host: Write /etc/novus/manifest.json + strip /tmp artifacts
  Web-->>Admin: WS {"type":"finish","url":"https://panel.domain.com"}
  Bin->>Bin: os.Remove(os.Executable()) (prod only)
  Bin->>Web: Graceful shutdown after 3s delay
```

## Структура исходных пакетов

| Пакет | Файлы | Назначение |
| --- | --- | --- |
| `cmd/installer` | `main.go` | Разбор флагов (`--dev`, `--dry-run`, `--listen`, `--version`), предварительная проверка с таймаутом 1 с, генерация токена, определение публичного IP (`api.ipify.org`, `ifconfig.me`), жизненный цикл HTTP-сервера, обработка сигналов |
| `internal/version` | `version.go` | Метаданные сборки (`Version`, `GitCommit`, `BuildDate`), передаваемые через `-ldflags -X` |
| `internal/preflight` | `preflight.go` | Проверка UID root, `/etc/os-release`, `/proc/meminfo`, `statfs("/")`, предупреждения о наличии утилит (`ssh`, `sudo`, `jq`, `openssl`), проверки привязки TCP-портов (`80`, `443`) |
| `internal/web` | `server.go`, `api.go`, `locales.go`, `stream.go` | Встраивание статического SPA, аутентификация по токену с переходом на cookie, обработка заголовка `Accept-Language` по RFC 7231, строгая проверка JSON в `POST /api/setup`, WebSocket-рассылка с повтором последнего кадра, встроенные каталоги локалей `en`/`ru` |
| `internal/orchestrator` | `runner.go`, `steps_system.go`, `bootstrap_go.go`, `master_key_seal.go`, `audit.go`, `validators.go` | Определение конвейера шагов, выполнение в PTY (`bash -lc`, таймаут 15 мин на шаг), первичная инициализация администратора PostgreSQL, запечатывание `NOVUS_HYBRID_AUTO_UNSEAL_V1`, генерация PKI ECDSA P-256, журнал аудита в формате JSON-lines, обработчики отката |
| `web` | `embed.go`, `dist/` | Статический интерфейс `go:embed dist/*` (`index.html`, `app.js`, `installer.css`, графические ресурсы логотипа) |

## Запуск и проверка токена

1. `main.go` разбирает флаги командной строки и сразу завершает работу, если передан `--version`.
2. `preflight.Run()` выполняется с ограничением `preflightDeadline = 1s`. При сбое выводится резервный диагностический баннер (примечание: в тексте сообщения упоминаются порты `80`/`443` даже при других причинах ошибки) и процесс завершается через `log.Fatalf`.
3. При каждом запуске процесса генерируется 16-байтный криптографически стойкий случайный токен (`crypto/rand`, в виде 32 hex-символов).
4. `detectHostHint()` выполняет исходящие HTTPS GET-запросы с таймаутом 2 секунды к `https://api.ipify.org` и `https://ifconfig.me/ip`, чтобы вывести доступный публичный IP на облачных ВМ, если `--listen` начинается с `:`. Если исходящий HTTPS недоступен, используется первый не-loopback IPv4-интерфейс, затем `127.0.0.1`.
5. `internal/web` запускает обычный HTTP-сервер (`ReadHeaderTimeout: 5s`, `IdleTimeout: 30s`). Переход на `/` с параметром `?token=<token>` устанавливает cookie `novus_installer_token` (`HttpOnly`, `SameSite=Strict`, `MaxAge=3600`, без флага `Secure`). Токен остается действительным для повторного использования на протяжении всего времени работы процесса установщика.

## Запечатывание мастер-ключа (`master_key_seal.go`)

Установщик запечатывает 32-байтный мастер-ключ Control-Plane (сгенерированный случайно или переданный оператором) в файл `/etc/novus/secrets/master.sealed` (`0640 root:novus`) в формате **`NOVUS_HYBRID_AUTO_UNSEAL_V1`**:

- **Алгоритм:** AES-256-GCM.
- **Аппаратный отпечаток:** `SHA-256(machine_id + primary_mac)`.
- **Ключ обертывания (wrapping key):** `SHA-256(fingerprint)`.
- **AAD:** `NOVUS_HYBRID_AUTO_UNSEAL_V1|<sha256_hex(fingerprint)>`.
- **Передача в systemd:** загружается в `novus-panel.service` через `LoadCredential=master.sealed:/etc/novus/secrets/master.sealed`.
- Также создается пустой файл-заглушка `/etc/novus/secrets/master.sealed.next` (`0600`) для последующих операций ротации.

Поскольку ключ запечатывания вычисляется из `/etc/machine-id` и основного MAC-адреса, клонирование диска или замена основного сетевого интерфейса нарушит автоматическую распечатку до повторного запечатывания на целевом хосте.

## Генерация внутренней PKI для mTLS

Если файл `/etc/novus/tls/ca.crt` еще не существует, установщик генерирует внутренний удостоверяющий центр (CA) и конечные сертификаты **ECDSA P-256** на чистом Go в каталоге `/etc/novus/tls/`:

| Артефакт | Срок действия | Subject / SAN | Назначение |
| --- | --- | --- | --- |
| `ca.crt` / `ca.key` (`0600`) | 10 лет | CN `novus-internal-ca` | Корневой CA для аутентификации локального канала gRPC между Panel и Agent |
| `agent.crt` / `agent.key` | 3 года | CN `localhost`, SAN `DNS:localhost, IP:127.0.0.1` | Серверная идентичность gRPC для `novus-agent` |
| `panel-client.crt` / `panel-client.key` | 3 года | CN `novus-panel` (`ExtKeyUsageClientAuth`) | Клиентский сертификат gRPC для `novus-panel` |

Дополнительные ключи хоста, создаваемые при их отсутствии:

- `/etc/novus/panel-go/node.kek` (`0600 novus:novus`) — 32-байтный ключ шифрования ключей (KEK) в base64 для учетных данных узлов.
- `/etc/novus/id-go/active.pem` (`0600 novus_id:novus_id`) — ключ подписи RSA-2048 в формате PKCS#8 для OIDC-токенов `novus-id` (RS256).

## Предварительная привязка локального агента (запечатывание `panel_nodes`)

Чтобы исключить ручную привязку после первого запуска, шаг 14 выполняет следующее:

1. Генерирует `agentUUID` в формате RFC 9562 **UUIDv7** и 32-байтный `stateKey`.
2. Записывает зашифрованный по AES-256-GCM файл `/etc/novus/agent.yaml` (`0600`), соответствующий YAML-формату `agentstate.Store` из `agent-core`, чтобы `novus-agent` запускался уже привязанным к `NOVUS_PANEL_UUID`.
3. Записывает `/etc/novus/novus-agent.env` (`0600`) с параметрами `NOVUS_AGENT_GRPC_LISTEN=127.0.0.1:9443`, путями к TLS-файлам, `NOVUS_AGENT_RESOURCE_PROFILE="standard"` и `NOVUS_AGENT_VFS_POLICY_MODE="scoped_runtime"`.
4. Добавляет или обновляет `NOVUS_LOCAL_AGENT_ID=<agentUUID>` в `/etc/novus/secrets/novus-panel.env`.
5. Устанавливает `novus-agent.service` и `novus-agent.service.d/20-resource-profile.conf`, затем включает и запускает `novus-agent`.
6. Вставляет запись о локальном узле (`127.0.0.1:9443`, `connection_type='direct'`, `meta.is_local=true`, `meta.grpc_tls_server_name='localhost'`) в таблицу `panel_nodes`.
7. Выполняет `novus-panel seal-node-grpc-secrets --apply` и `novus-panel seed-ref-options` (в настоящее время обернуто в `|| true`, поэтому проверяйте `journalctl`, если секреты узла окажутся незапечатанными).

## Инициализация первого администратора (`bootstrap_go.go`)

Шаг 15 хеширует пароль оператора с помощью **bcrypt** (`DefaultCost`, максимум 72 байта), применяет канонизацию адресов Gmail (точки, `+`, `googlemail`) и вставляет запись напрямую в базу данных PostgreSQL `novus_id`:

- `public_id = nid_id = 'NID-0000000'`
- `language_pref = 'ru'`, `security_level = 'standard'`, `status = 'active'`
- Назначенная роль: **`global_admin`** (не `system_admin`, что позволяет избежать обязательного входа через WebAuthn Passkey)
- Обновляет `nomenclature_counters` (`shared`, `identity.nid`), устанавливая `initial_nid_issued = true` и `current_value = GREATEST(current_value, 1)`
- Перезапускает `novus-panel` (без повторного цикла опроса `/api/health` после перезапуска)

## Журнал аудита и самоуничтожение

- **Журнал аудита:** открывает `/etc/novus/installer-audit.log` (`0600`, JSON-lines, без ротации журналов). При невозможности открыть файл вывод перенаправляется в `os.Stderr`.
- **Самоудаление (`maybeSelfDestruct()`):** выполняет `os.Remove(os.Executable())` после отправки WebSocket-кадра `finish` **только** при условии `!devMode && !dryRun` и успешного выполнения всех шагов.
- **Завершение работы:** `OnComplete` делает паузу `3s` после завершения и отменяет корневой контекст, запуская корректную остановку HTTP-сервера с таймаутом `5s`. При сбое установки сервер остается запущенным до получения `SIGINT` или `SIGTERM`, чтобы оператор мог изучить вывод терминала.
