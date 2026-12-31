---
id: panel-core-contributing
cluster: novus-os
category: panel-core-panel-core-general
order: 18
status: active
version: 0.12.1-dev
title: "Участь у розробці panel-core"
description: "Робота з гілками, стандарти кодування, вимоги до документації, відповідність OpenAPI, правила i18n та рекомендації з безпеки для контриб'юторів panel-core."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/CONTRIBUTING.md
managed_by: sync_private_docs
---
# Участь у розробці `panel-core`

## Гілки та коміти

- Активна гілка розробки: **`GO`**
- Конвенційні коміти: `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `security:`
- **Не** додавайте згадок про авторство ШІ або генерацію за допомогою ШІ у вихідні файли, коміти, журнали змін, маніфести, примітки до релізів або документацію.

## Архітектурні правила

1. **Межа Control-Plane:** додавайте серверний код до `core-go/internal/domains/<domain>/`, а спільні примітиви — до `core-go/internal/platform/`. Ніколи не викликайте команди оболонки хоста, `sudo` або сокети Docker з обробників панелі — делегуйте операції через контракти gRPC `novus-agent`.
2. **Межа фронтенду:** розміщуйте функції інтерфейсу в `resources/js/modules/<Module>/` з використанням SFC Vue 3.5, Pinia, `vue-router` (`resources/js/router/index.ts`) та семантичних токенів Tailwind CSS 4.3 із `resources/css/themes.css`. Залиште Alpine.js лише для інтерактивних віджетів на Dashboard/Overview.
3. **Відповідність i18n:** пропускайте всі рядки інтерфейсу через `resources/locales/{en,ru,uk}/`.
4. **Відповідність OpenAPI:** кожний доданий, видалений або змінений маршрут HTTP повинен оновлювати `docs/api-reference/openapi_3.1.yaml` і проходити перевірку `go run ./cmd/audit-go-openapi -strict`.
5. **Міграції бази даних:** пишіть ідемпотентні міграції PostgreSQL 18 у `database/migrations_pg/` з унікальними числовими префіксами та ідентифікаторами `UUIDv7`. Використовуйте функції `SECURITY DEFINER` під час звуження меж привілеїв.

## Стандарти документації

- **Єдине джерело істини англійською мовою (SSOT):** створюйте всю репозиторну та публічну документацію **англійською мовою**. Локалізація (`ru`, `uk`) виконується далі за конвеєром через `projects-docs` і публікується через `POST /api/docs`.
- **Лише нейтральні заповнювачі:** ніколи не вказуйте реальні робочі домени, IP-адреси, облікові дані або закриті ключі в документації; використовуйте `panel.domain.com`, `id.domain.com`, `docs.domain.com`, `node1.domain.com`, `admin@domain.com`.
- **Чесне маркування статусу:** явно позначайте заглушки, функції на етапі попереднього перегляду та відкладені можливості (див. ADR 0004).
- **Приватне проти публічного:** розміщуйте аудити, докази міграції та чернетки в `docs/dev/` (виключено з експорту `projects-docs`).
- **Критерій приймання:** оновлюйте `CHANGELOG.md` і зачеплені файли `docs/` у тому самому наборі змін, включно з описом покриття UI, API/CLI/змінних середовища та трасованістю файлів.

## Обов'язкові перевірки перед злиттям

```bash
npm run i18n:parity || true
npm run style:audit || true
cd core-go && go test ./... -count=1 && go vet ./... && go run ./cmd/audit-go-openapi -strict
```

Фіксуйте `core-go/go.sum` та `package-lock.json` у комітах під час зміни залежностей.
