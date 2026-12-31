---
id: module-oim-iam-technical-spec
cluster: novus-os
category: modules-modules-oim-iam
order: 50
status: backend-only-in-modules
version: 1.0.0
title: "Управление доступом OIM / IAM — техническая спецификация"
description: "Проверенный контракт манифеста, владение Go-доменами, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релиза для модуля oim-iam."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/technical-spec.md
managed_by: sync_private_docs
---
# Управление доступом OIM / IAM — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `oim-iam` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `identity` / `is_core=false` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\OimIam\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — актуальная среда выполнения Go `1.27`)* |
| **Устанавливается при настройке** | `false`  |
| **Слот UI** | Боковое меню (`route: /iam`, `icon: fingerprint`, `order: 11`, `label: sidebar.oim`) |
| **Зависимости** | `users` (>=1.0.0) |
| **Артефакты релиза (`releases/oim-iam/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Владение Go Control-Plane (`panel-core`)

- **Статус:** Активный бэкенд на Go (`iam`) · В дереве `modules` только бэкенд
- **Домен(ы) Go:** `internal/domains/iam` (10 файлов Go, 16 маршрутов mux)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **16 путей**, **16 операций**

## 3. Объявленные разрешения

- `platform.iam.admin`
- `platform.access.manage`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (42 файла)

- `Modules/SecurityIAM/Http/access_iam_oim_http.php`
- `Modules/SecurityIAM/Http/auth_session_mfa_http.php`
- `Modules/SecurityIAM/Http/identity_users_profile_http.php`
- `Modules/SecurityIAM/Http/security_hub_entrance_http.php`
- `Modules/SecurityIAM/Http/security_runtime_http_http.php`
- `Modules/SecurityIAM/Http/sso_oidc_core_http.php`
- `Modules/SecurityIAM/Providers/access_iam_oim.php`
- `Modules/SecurityIAM/Providers/auth_session_mfa.php`
- `Modules/SecurityIAM/Providers/identity_users_profile.php`
- `Modules/SecurityIAM/Providers/security_core.php`
- `Modules/SecurityIAM/Providers/security_hub_entrance.php`
- `Modules/SecurityIAM/Providers/security_identity_provisioning_consumer.php`
- `Modules/SecurityIAM/Providers/security_identity_provisioning_service.php`
- `Modules/SecurityIAM/Providers/security_runtime_http.php`
- `Modules/SecurityIAM/Providers/sso_oidc_core.php`
- `Modules/SecurityIAM/Routes/api_iam_auth_sso.php`
- `Modules/SecurityIAM/Routes/api_identity_profile_ssh.php`
- `Modules/SecurityIAM/Routes/api_security_hub.php`
- `Modules/SecurityIAM/Routes/api_security_hub_2fa.php`
- `Modules/SecurityIAM/Routes/api_users.php`
- `Modules/SecurityIAM/Services/access_iam_oim_services.php`
- `Modules/SecurityIAM/Services/auth_session_mfa_services.php`
- `Modules/SecurityIAM/Services/identity_users_profile_services.php`
- `Modules/SecurityIAM/Services/security_core_services.php`
- `Modules/SecurityIAM/Services/security_identity_provisioning_consumer_services.php`
- `Modules/SecurityIAM/Services/security_identity_provisioning_service_services.php`
- `Modules/SecurityIAM/Services/security_runtime_http_services.php`
- `Modules/SecurityIAM/Services/sso_oidc_core_services.php`
- `Services/Access/AccessAuthService.php`
- `Services/Access/ApiKeyService.php`
- *... и ещё 12 файлов*

### `src/Frontend/` (1 файл)

- `Oim/style.css`

### `database/` (2 файла)

- `migrations/0004_novus_id_oim_pg18.sql`
- `migrations/0014_novus_id_iam_vfs_baseline_pg18.sql`

### `tests/` (0 файлов)

*(отсутствуют)*

### `src/Agent/` (0 файлов)

*(отсутствуют)*

## 5. Матрица активных эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/iam/overview` | GET /api/iam/overview |
| `GET` | `/api/iam/policy-group` | GET /api/iam/policy-group |
| `POST` | `/api/iam/policy-group/create` | POST /api/iam/policy-group/create |
| `POST` | `/api/iam/policy-group/delete` | POST /api/iam/policy-group/delete |
| `POST` | `/api/iam/policy-group/policy/toggle` | POST /api/iam/policy-group/policy/toggle |
| `POST` | `/api/iam/policy-group/role/toggle` | POST /api/iam/policy-group/role/toggle |
| `POST` | `/api/iam/policy-group/update` | POST /api/iam/policy-group/update |
| `GET` | `/api/iam/policy-groups` | GET /api/iam/policy-groups |
| `GET` | `/api/iam/role` | GET /api/iam/role |
| `POST` | `/api/iam/role/create` | POST /api/iam/role/create |
| `POST` | `/api/iam/role/delete` | POST /api/iam/role/delete |
| `POST` | `/api/iam/role/permission` | POST /api/iam/role/permission |
| `POST` | `/api/iam/role/update` | POST /api/iam/role/update |
| `GET` | `/api/iam/vfs-rules` | GET /api/iam/vfs-rules |
| `POST` | `/api/iam/vfs-rules/create` | POST /api/iam/vfs-rules/create |
| `POST` | `/api/iam/vfs-rules/delete` | POST /api/iam/vfs-rules/delete |

## 6. Примечания по валидации и упаковке

- Запускайте `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов должны включать `.tar.gz`, `.sha256` и подпись RSA-SHA256 `.sig.json`, подписанную ключом с ID `sgc-novus-modules`, перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения этого модуля:

- `src/Frontend/Oim/style.css` — заглушка-комментарий размером 49 байт (внутри каталога модуля нет компонентов, представлений или маршрутов Vue).
- Устаревший каталог `src/Backend/Modules/SecurityIAM/` дублирует более 85 маршрутов, не относящихся к IAM, из доменов `auth`, `sso`, `security`, `users` и `profile`.
