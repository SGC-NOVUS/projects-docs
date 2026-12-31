---
id: installer-architecture
cluster: novus-os
category: installer-installer-architecture
order: 30
status: active
version: 0.2.4-dev
title: "Архітектура інсталятора"
description: "Внутрішня будова novus-installer: життєвий цикл запуску, оркестрація конвеєра, гібридне шифрування master.sealed, генерація ECDSA mTLS CA та попередня прив’язка агента за UUIDv7."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/ARCHITECTURE.md
managed_by: sync_private_docs
---
# Архітектура інсталятора

`novus-installer` — це єдиний статичний бінарний файл на Go (`./cmd/installer`) із вбудованим веб-інтерфейсом (`web/embed.go` → `web/dist/`). Він координує підготовку хоста, розгортання релізу, міграції бази даних, запечатування секретів, генерацію внутрішньої PKI, попередню прив’язку локального агента та активацію служб, після чого завершує роботу й видаляє сам себе.

## Високорівневий життєвий цикл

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

## Структура вихідних пакетів

| Пакет | Файли | Призначення |
| --- | --- | --- |
| `cmd/installer` | `main.go` | Розбір прапорців (`--dev`, `--dry-run`, `--listen`, `--version`), попередня перевірка з обмеженням 1 с, генерація токена, визначення публічного IP (`api.ipify.org`, `ifconfig.me`), життєвий цикл HTTP-сервера, обробка сигналів |
| `internal/version` | `version.go` | Метадані збірки (`Version`, `GitCommit`, `BuildDate`), які передаються через `-ldflags -X` |
| `internal/preflight` | `preflight.go` | Перевірка UID root, `/etc/os-release`, `/proc/meminfo`, `statfs("/")`, попередження щодо наявності утиліт (`ssh`, `sudo`, `jq`, `openssl`), перевірки прив’язки TCP-портів (`80`, `443`) |
| `internal/web` | `server.go`, `api.go`, `locales.go`, `stream.go` | Вбудовування статичного SPA, автентифікація за токеном із переходом на cookie, обробка заголовка `Accept-Language` за RFC 7231, сувора валідація JSON у `POST /api/setup`, WebSocket-трансляція з повтором останнього кадру, вбудовані каталоги локалей `en`/`ru` |
| `internal/orchestrator` | `runner.go`, `steps_system.go`, `bootstrap_go.go`, `master_key_seal.go`, `audit.go`, `validators.go` | Опис конвеєра кроків, виконання в PTY (`bash -lc`, таймаут 15 хв на крок), початкова ініціалізація адміністратора PostgreSQL, запечатування `NOVUS_HYBRID_AUTO_UNSEAL_V1`, генерація PKI ECDSA P-256, журнал аудиту у форматі JSON-lines, обробники відкату |
| `web` | `embed.go`, `dist/` | Статичний інтерфейс `go:embed dist/*` (`index.html`, `app.js`, `installer.css`, ресурси логотипа) |

## Запуск і перевірка токена

1. `main.go` розбирає прапорці командного рядка й одразу завершує роботу, якщо вказано `--version`.
2. `preflight.Run()` виконується з обмеженням `preflightDeadline = 1s`. У разі збою виводиться резервний діагностичний банер (примітка: текст повідомлення згадує порти `80`/`443` навіть за інших причин помилки), а процес завершується через `log.Fatalf`.
3. Під час кожного запуску процесу генерується 16-байтний криптографічно стійкий випадковий токен (`crypto/rand`, закодований як 32 hex-символи).
4. `detectHostHint()` виконує вихідні HTTPS GET-запити з таймаутом 2 секунди до `https://api.ipify.org` та `https://ifconfig.me/ip`, щоб вивести доступний публічний IP на хмарних ВМ, коли `--listen` починається з `:`. Якщо вихідний HTTPS недоступний, використовується перший не-loopback IPv4-інтерфейс, а далі `127.0.0.1`.
5. `internal/web` запускає звичайний HTTP-сервер (`ReadHeaderTimeout: 5s`, `IdleTimeout: 30s`). Відвідування `/` із параметром `?token=<token>` встановлює cookie `novus_installer_token` (`HttpOnly`, `SameSite=Strict`, `MaxAge=3600`, без прапорця `Secure`). Токен залишається придатним для повторного використання протягом усього часу роботи процесу інсталятора.

## Запечатування майстер-ключа (`master_key_seal.go`)

Інсталятор запечатує 32-байтний майстер-ключ Control-Plane (згенерований випадково або переданий оператором) у файл `/etc/novus/secrets/master.sealed` (`0640 root:novus`) у форматі **`NOVUS_HYBRID_AUTO_UNSEAL_V1`**:

- **Алгоритм:** AES-256-GCM.
- **Апаратний відбиток:** `SHA-256(machine_id + primary_mac)`.
- **Ключ обгортання (wrapping key):** `SHA-256(fingerprint)`.
- **AAD:** `NOVUS_HYBRID_AUTO_UNSEAL_V1|<sha256_hex(fingerprint)>`.
- **Передача до systemd:** завантажується в `novus-panel.service` через `LoadCredential=master.sealed:/etc/novus/secrets/master.sealed`.
- Також створюється порожній файл-заглушка `/etc/novus/secrets/master.sealed.next` (`0600`) для подальших сценаріїв ротації.

Оскільки ключ запечатування обчислюється з `/etc/machine-id` та основної MAC-адреси, клонування диска або заміна основного мережевого інтерфейсу порушить автоматичне розпечатування до повторного запечатування на цільовому хості.

## Генерація внутрішньої PKI для mTLS

Якщо файл `/etc/novus/tls/ca.crt` ще не існує, інсталятор генерує внутрішній центр сертифікації (CA) та кінцеві сертифікати **ECDSA P-256** на чистому Go в каталозі `/etc/novus/tls/`:

| Артефакт | Термін дії | Subject / SAN | Призначення |
| --- | --- | --- | --- |
| `ca.crt` / `ca.key` (`0600`) | 10 років | CN `novus-internal-ca` | Кореневий CA для автентифікації локального каналу gRPC між Panel та Agent |
| `agent.crt` / `agent.key` | 3 роки | CN `localhost`, SAN `DNS:localhost, IP:127.0.0.1` | Серверна ідентичність gRPC для `novus-agent` |
| `panel-client.crt` / `panel-client.key` | 3 роки | CN `novus-panel` (`ExtKeyUsageClientAuth`) | Клієнтський сертифікат gRPC для `novus-panel` |

Додаткові ключі хоста, що створюються за їхньої відсутності:

- `/etc/novus/panel-go/node.kek` (`0600 novus:novus`) — 32-байтний ключ шифрування ключів (KEK) у base64 для облікових даних вузлів.
- `/etc/novus/id-go/active.pem` (`0600 novus_id:novus_id`) — ключ підпису RSA-2048 у форматі PKCS#8 для OIDC-токенів `novus-id` (RS256).

## Попередня прив’язка локального агента (запечатування `panel_nodes`)

Щоб не вимагати ручної прив’язки після першого запуску, крок 14 виконує такі дії:

1. Генерує `agentUUID` у форматі RFC 9562 **UUIDv7** і 32-байтний `stateKey`.
2. Записує зашифрований за AES-256-GCM файл `/etc/novus/agent.yaml` (`0600`), який відповідає YAML-формату `agentstate.Store` з `agent-core`, щоб `novus-agent` запускався вже прив’язаним до `NOVUS_PANEL_UUID`.
3. Записує `/etc/novus/novus-agent.env` (`0600`) із параметрами `NOVUS_AGENT_GRPC_LISTEN=127.0.0.1:9443`, шляхами до TLS-файлів, `NOVUS_AGENT_RESOURCE_PROFILE="standard"` та `NOVUS_AGENT_VFS_POLICY_MODE="scoped_runtime"`.
4. Додає або оновлює `NOVUS_LOCAL_AGENT_ID=<agentUUID>` у `/etc/novus/secrets/novus-panel.env`.
5. Встановлює `novus-agent.service` і `novus-agent.service.d/20-resource-profile.conf`, після чого вмикає та запускає `novus-agent`.
6. Додає запис про локальний вузол (`127.0.0.1:9443`, `connection_type='direct'`, `meta.is_local=true`, `meta.grpc_tls_server_name='localhost'`) до таблиці `panel_nodes`.
7. Виконує `novus-panel seal-node-grpc-secrets --apply` і `novus-panel seed-ref-options` (наразі обгорнуто в `|| true`, тож перевіряйте `journalctl`, якщо секрети вузла виявляться незапечатаними).

## Ініціалізація першого адміністратора (`bootstrap_go.go`)

Крок 15 хешує пароль оператора за допомогою **bcrypt** (`DefaultCost`, максимум 72 байти), застосовує канонізацію адрес Gmail (крапки, `+`, `googlemail`) і вставляє запис напряму в базу даних PostgreSQL `novus_id`:

- `public_id = nid_id = 'NID-0000000'`
- `language_pref = 'ru'`, `security_level = 'standard'`, `status = 'active'`
- Призначена роль: **`global_admin`** (не `system_admin`, щоб уникнути обов’язкового входу через WebAuthn Passkey)
- Оновлює `nomenclature_counters` (`shared`, `identity.nid`), встановлюючи `initial_nid_issued = true` і `current_value = GREATEST(current_value, 1)`
- Перезапускає `novus-panel` (без повторного циклу перевірки `/api/health` після перезапуску)

## Журнал аудиту та самовидалення

- **Журнал аудиту:** відкриває `/etc/novus/installer-audit.log` (`0600`, JSON-lines, без ротації журналів). Якщо файл неможливо відкрити, запис спрямовується в `os.Stderr`.
- **Самовидалення (`maybeSelfDestruct()`):** виконує `os.Remove(os.Executable())` після надсилання WebSocket-кадру `finish` **лише** тоді, коли `!devMode && !dryRun` та всі кроки завершилися успішно.
- **Завершення роботи:** `OnComplete` робить паузу `3s` після завершення та скасовує кореневий контекст, запускаючи коректне завершення HTTP-сервера з таймаутом `5s`. У разі збою встановлення сервер залишається запущеним до отримання `SIGINT` або `SIGTERM`, щоб оператор міг переглянути вивід термінала.
