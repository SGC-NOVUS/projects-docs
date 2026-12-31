---
id: installer-frontend
cluster: novus-os
category: installer-installer-reference
order: 70
status: active
version: 0.2.4-dev
title: Встроенный веб-интерфейс
description: 'Архитектура встроенного мастера Vue 3 в web/dist, зависимости CDN во время выполнения, обработка локалей, различия политики паролей и ограничения интерфейса.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/FRONTEND.md
managed_by: sync_private_docs
---
# Встроенный веб-интерфейс

`novus-installer` встраивает свой фронтенд непосредственно в бинарный файл Go через `web/embed.go` (`//go:embed dist/*`). В этом репозитории **нет `package.json`, нет шага сборки Vite и нет каталога `web/src/`**.

## Структура файлов

| Путь | Назначение |
| --- | --- |
| `web/embed.go` | Встраивает `web/dist/` в бинарный файл Go |
| `web/dist/index.html` | Основная HTML-оболочка и шаблон Vue (строки 4123–4969 — отключенный блок `type="text/plain" data-disabled="legacy-installer-script"`; строка 4970 загружает `/app.js`) |
| `web/dist/app.js` | Активная логика приложения Vue 3 (`wizardKeys`, валидация, клиент WebSocket, `downloadCredentials()`) |
| `web/dist/installer.css` | Скомпилированная таблица стилей (сгенерирована с помощью `tailwind.config.cjs` / `tailwind.input.css`) |
| `web/dist/assets/novus-logo-320.{png,webp}` | Графические ресурсы бренда установщика |
| `internal/web/locales/{en,ru}.json` | **Авторитетные** встроенные файлы локалей (по 365 конечных ключей в каждом), отдаваемые через `GET /api/locales/{lang}` |
| `web/dist/api/locales/{en,ru}` | Устаревший статический снимок (по 348 ключей; не является авторитетным) |

> **Примечание о гигиене репозитория:** `web/dist/` указан в `.gitignore`, но в настоящее время отслеживается в git, чтобы сборка Go работала без внешнего конвейера сборки фронтенда.

## Зависимости CDN во время выполнения

Во время выполнения браузер загружает следующие библиотеки из публичных CDN:

- `https://cdn.jsdelivr.net` — `vue@3`, `vue-i18n@9`, `@xterm/xterm@5.5.0`, `@xterm/addon-fit@0.10.0`
- `https://fonts.googleapis.com` / `https://fonts.gstatic.com` — шрифты интерфейса

Если у браузера оператора нет исходящего доступа в интернет (изолированная среда без интернета), интерфейс мастера не сможет инициализироваться.

## Режимы и шаги мастера

- `wizardKeys`: `['welcome', 'mode', 'domain', 'admin', 'database', 'security', 'integrations']` (7 шагов)
- `installing`: полноэкранный PTY-терминал `xterm` и плавающий зеленый баннер с кнопкой **`Download TXT`** (`downloadCredentials()` → `novus-credentials.txt`)
- `success`: карточка завершения с URL панели, ссылкой **Open Panel**, кнопкой **`Download TXT`** (исправление `v0.2.4-dev+`, чтобы учетные данные оставались доступны для скачивания после перехода из `installing`) и кнопкой перезапуска

## Согласование локализации

При отдаче `/` или `/index.html` `internal/web/server.go` определяет исходную локаль в следующем порядке приоритета:

1. Параметр запроса `?lang=en|ru`
2. Cookie `novus_installer_lang`
3. Заголовок `Accept-Language` по RFC 7231

Сервер записывает `lang="..."` и `translate="no"` (класс `notranslate`) в `<html>`, а также заголовки `Content-Language` и `Vary: Accept-Language`. В браузере активная локаль сохраняется в `localStorage['novus_installer_locale']` и дублируется в `novus_installer_lang`.

## Известные расхождения интерфейса

- **Правила паролей:** `app.js` проверяет все 5 условий (длина `>= 12`, заглавная буква, строчная буква, цифра, спецсимвол), тогда как серверный `validators.go` принимает длину `>= 12` с 3 из 4 классов символов.
- **Устаревшие резервные строки:** `inlineFallbackMessages` внутри `app.js` и отключенный скрипт в `index.html` все еще содержат несколько устаревших упоминаний MariaDB (локали времени выполнения из `internal/web/locales/` актуальны).
- **Скрытие секретов на стороне клиента:** маскирование по регулярным выражениям в `app.js` выполняется только для некорректных не-JSON *текстовых* фреймов, но никогда для бинарных PTY-фреймов `ArrayBuffer`.
- **Доступные для выбора нереализованные параметры:** интерфейс по-прежнему отображает переключатели для восстановления (Restore), защитного входа (Security Entrance), 11 интеграций, Cloudflare KMS и TPM2, хотя шаг 16 завершается ошибкой `legacy_php_bootstrap_removed`, а TPM2 является пустой операцией (no-op).
