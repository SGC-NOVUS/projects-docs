---
id: panel-core-contributing
cluster: novus-os
category: panel-core-panel-core-general
order: 18
status: active
version: 0.12.1-dev
title: "Участие в разработке panel-core"
description: "Работа с ветками, стандарты кодирования, требования к документации, соответствие OpenAPI, правила i18n и рекомендации по безопасности для контрибьюторов panel-core."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/CONTRIBUTING.md
managed_by: sync_private_docs
---
# Участие в разработке `panel-core`

## Ветки и коммиты

- Активная ветка разработки: **`GO`**
- Конвенциональные коммиты: `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `security:`
- **Не** добавляйте упоминания об авторстве ИИ или генерации с помощью ИИ в исходные файлы, коммиты, журналы изменений, манифесты, примечания к релизам или документацию.

## Архитектурные правила

1. **Граница Control-Plane:** добавляйте серверный код в `core-go/internal/domains/<domain>/`, а общие примитивы — в `core-go/internal/platform/`. Никогда не вызывайте команды оболочки хоста, `sudo` или сокеты Docker из обработчиков панели — делегируйте операции через контракты gRPC `novus-agent`.
2. **Граница фронтенда:** размещайте функции интерфейса в `resources/js/modules/<Module>/` с использованием SFC Vue 3.5, Pinia, `vue-router` (`resources/js/router/index.ts`) и семантических токенов Tailwind CSS 4.3 из `resources/css/themes.css`. Оставьте Alpine.js только для интерактивных виджетов на Dashboard/Overview.
3. **Соответствие i18n:** пропускайте все строки интерфейса через `resources/locales/{en,ru,uk}/`.
4. **Соответствие OpenAPI:** каждый добавленный, удаленный или измененный маршрут HTTP должен обновлять `docs/api-reference/openapi_3.1.yaml` и проходить проверку `go run ./cmd/audit-go-openapi -strict`.
5. **Миграции базы данных:** пишите идемпотентные миграции PostgreSQL 18 в `database/migrations_pg/` с уникальными числовыми префиксами и идентификаторами `UUIDv7`. Используйте функции `SECURITY DEFINER` при сужении границ привилегий.

## Стандарты документации

- **Единый источник истины на английском языке (SSOT):** создавайте всю репозиторную и публичную документацию на **английском языке**. Локализация (`ru`, `uk`) выполняется ниже по конвейеру через `projects-docs` и публикуется через `POST /api/docs`.
- **Только нейтральные заполнители:** никогда не указывайте реальные рабочие домены, IP-адреса, учетные данные или закрытые ключи в документации; используйте `panel.domain.com`, `id.domain.com`, `docs.domain.com`, `node1.domain.com`, `admin@domain.com`.
- **Честная маркировка статуса:** явно помечайте заглушки, функции на этапе предварительного просмотра и отложенные возможности (см. ADR 0004).
- **Приватное против публичного:** размещайте аудиты, доказательства миграции и черновики в `docs/dev/` (исключено из экспорта `projects-docs`).
- **Критерий приемки:** обновляйте `CHANGELOG.md` и затронутые файлы `docs/` в том же наборе изменений, включая описание покрытия UI, API/CLI/переменных окружения и трассируемость файлов.

## Обязательные проверки перед слиянием

```bash
npm run i18n:parity || true
npm run style:audit || true
cd core-go && go test ./... -count=1 && go vet ./... && go run ./cmd/audit-go-openapi -strict
```

Фиксируйте `core-go/go.sum` и `package-lock.json` в коммитах при изменении зависимостей.
