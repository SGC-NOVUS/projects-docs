---
id: installer-frontend
cluster: novus-os
category: installer-installer-reference
order: 70
status: active
version: 0.2.4-dev
title: Вбудований вебінтерфейс
description: 'Архітектура вбудованого майстра Vue 3 у web/dist, залежності CDN під час виконання, обробка локалей, відмінності політики паролів та обмеження інтерфейсу.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/FRONTEND.md
managed_by: sync_private_docs
---
# Вбудований вебінтерфейс

`novus-installer` вбудовує свій фронтенд безпосередньо в бінарний файл Go через `web/embed.go` (`//go:embed dist/*`). У цьому репозиторії **немає `package.json`, немає кроку збірки Vite і немає каталогу `web/src/`**.

## Структура файлів

| Шлях | Призначення |
| --- | --- |
| `web/embed.go` | Вбудовує `web/dist/` у бінарний файл Go |
| `web/dist/index.html` | Основна HTML-оболонка та шаблон Vue (рядки 4123–4969 — вимкнений блок `type="text/plain" data-disabled="legacy-installer-script"`; рядок 4970 завантажує `/app.js`) |
| `web/dist/app.js` | Активна логіка застосунку Vue 3 (`wizardKeys`, валідація, клієнт WebSocket, `downloadCredentials()`) |
| `web/dist/installer.css` | Скомпільована таблиця стилів (згенерована за допомогою `tailwind.config.cjs` / `tailwind.input.css`) |
| `web/dist/assets/novus-logo-320.{png,webp}` | Графічні ресурси бренду інсталятора |
| `internal/web/locales/{en,ru}.json` | **Авторитетні** вбудовані файли локалей (по 365 кінцевих ключів у кожному), що віддаються через `GET /api/locales/{lang}` |
| `web/dist/api/locales/{en,ru}` | Застарілий статичний знімок (по 348 ключів; не є авторитетним) |

> **Примітка про гігієну репозиторію:** `web/dist/` зазначено в `.gitignore`, але наразі відстежується в git, щоб збірки Go працювали без зовнішнього конвеєра збірки фронтенду.

## Залежності CDN під час виконання

Під час виконання браузер завантажує такі бібліотеки з публічних CDN:

- `https://cdn.jsdelivr.net` — `vue@3`, `vue-i18n@9`, `@xterm/xterm@5.5.0`, `@xterm/addon-fit@0.10.0`
- `https://fonts.googleapis.com` / `https://fonts.gstatic.com` — шрифти інтерфейсу

Якщо браузер оператора не має вихідного доступу до інтернету (ізольоване середовище без інтернету), інтерфейс майстра не зможе ініціалізуватися.

## Режими та кроки майстра

- `wizardKeys`: `['welcome', 'mode', 'domain', 'admin', 'database', 'security', 'integrations']` (7 кроків)
- `installing`: повноекранний PTY-термінал `xterm` і плаваючий зелений банер із кнопкою **`Download TXT`** (`downloadCredentials()` → `novus-credentials.txt`)
- `success`: картка завершення з URL панелі, посиланням **Open Panel**, кнопкою **`Download TXT`** (виправлення `v0.2.4-dev+`, щоб облікові дані залишалися доступними для завантаження після переходу з `installing`) і кнопкою перезапуску

## Узгодження локалізації

Під час віддачі `/` або `/index.html` `internal/web/server.go` визначає початкову локаль у такому порядку пріоритету:

1. Параметр запиту `?lang=en|ru`
2. Cookie `novus_installer_lang`
3. Заголовок `Accept-Language` за RFC 7231

Сервер записує `lang="..."` і `translate="no"` (клас `notranslate`) у `<html>`, а також заголовки `Content-Language` і `Vary: Accept-Language`. У браузері активна локаль зберігається в `localStorage['novus_installer_locale']` і дублюється в `novus_installer_lang`.

## Відомі розбіжності інтерфейсу

- **Правила паролів:** `app.js` перевіряє всі 5 умов (довжина `>= 12`, велика літера, мала літера, цифра, спецсимвол), тоді як серверний `validators.go` приймає довжину `>= 12` із 3 із 4 класів символів.
- **Застарілі резервні рядки:** `inlineFallbackMessages` усередині `app.js` і вимкнений скрипт в `index.html` усе ще містять кілька застарілих згадок MariaDB (локалі часу виконання з `internal/web/locales/` є актуальними).
- **Приховування секретів на боці клієнта:** маскування за регулярними виразами в `app.js` виконується лише для некоректних не-JSON *текстових* фреймів, але ніколи для бінарних PTY-фреймів `ArrayBuffer`.
- **Доступні для вибору нереалізовані параметри:** інтерфейс і далі відображає перемикачі для відновлення (Restore), захисного входу (Security Entrance), 11 інтеграцій, Cloudflare KMS і TPM2, хоча крок 16 завершується помилкою `legacy_php_bootstrap_removed`, а TPM2 є порожньою операцією (no-op).
