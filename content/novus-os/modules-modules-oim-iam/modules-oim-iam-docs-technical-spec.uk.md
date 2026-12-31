---
id: module-oim-iam-technical-spec
cluster: novus-os
category: modules-modules-oim-iam
order: 50
status: backend-only-in-modules
version: 1.0.0
title: "Керування доступом OIM / IAM — технічна специфікація"
description: "Перевірений контракт маніфесту, володіння Go-доменами, повний перелік файлів, мапа кінцевих точок OpenAPI 3.1 і статус підпису релізу для модуля oim-iam."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/technical-spec.md
managed_by: sync_private_docs
---
# Керування доступом OIM / IAM — технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `oim-iam` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `identity` / `is_core=false` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\OimIam\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — актуальне середовище виконання Go `1.27`)* |
| **Встановлюється під час налаштування** | `false`  |
| **Слот UI** | Бічне меню (`route: /iam`, `icon: fingerprint`, `order: 11`, `label: sidebar.oim`) |
| **Залежності** | `users` (>=1.0.0) |
| **Артефакти релізу (`releases/oim-iam/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Володіння Go Control-Plane (`panel-core`)

- **Статус:** Активний бекенд на Go (`iam`) · У дереві `modules` лише бекенд
- **Домен(и) Go:** `internal/domains/iam` (10 файлів Go, 16 маршрутів mux)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **16 шляхів**, **16 операцій**

## 3. Оголошені дозволи

- `platform.iam.admin`
- `platform.access.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (42 файли)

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
- *... та ще 12 файлів*

### `src/Frontend/` (1 файл)

- `Oim/style.css`

### `database/` (2 файли)

- `migrations/0004_novus_id_oim_pg18.sql`
- `migrations/0014_novus_id_iam_vfs_baseline_pg18.sql`

### `tests/` (0 файлів)

*(відсутні)*

### `src/Agent/` (0 файлів)

*(відсутні)*

## 5. Матриця активних кінцевих точок OpenAPI 3.1

| Метод(и) | Шлях | Опис |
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

## 6. Примітки щодо валідації та пакування

- Запускайте `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів мають містити `.tar.gz`, `.sha256` і підпис RSA-SHA256 `.sig.json`, підписаний ключем з ID `sgc-novus-modules`, перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження цього модуля:

- `src/Frontend/Oim/style.css` — заглушка-коментар розміром 49 байт (усередині каталогу модуля немає компонентів, подань або маршрутів Vue).
- Застарілий каталог `src/Backend/Modules/SecurityIAM/` дублює понад 85 маршрутів, що не стосуються IAM, із доменів `auth`, `sso`, `security`, `users` і `profile`.
