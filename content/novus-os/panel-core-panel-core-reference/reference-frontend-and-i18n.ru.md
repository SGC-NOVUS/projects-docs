---
id: panel-core-frontend-i18n
cluster: novus-os
category: panel-core-panel-core-reference
order: 50
status: active
version: 0.12.1-dev
title: "Фронтенд-стек, темы и локализация"
description: "Архитектура фронтенда на базе Vue 3.5 / Vite 8 / Tailwind CSS 4.3, навигация AppShell, расхождение токенов тем, структура i18n (5 249 ключей), компиляция шаблонов писем и отложенные модули."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/frontend-and-i18n.md
managed_by: sync_private_docs
---
# Фронтенд-стек, темы и локализация

## Стек сборки (`package.json`)

Node.js (`>=26.1.0 <27`) требуется **только на этапе сборки**; скомпилированные ресурсы встраиваются внутрь `novus-panel` (`core-go/web/dist`) и `novus-id` (`core-go/internal/domains/novusid/web/dist`).

- **Ядро:** Vue `^3.5.47`, Vite `^8.4.1`, Tailwind CSS `^4.3.5` (`@tailwindcss/vite`), Pinia `^3.0.4`, `vue-router ^5.6.1`, `vue-i18n ^11.4.26`
- **Виджеты и визуализация:** Alpine.js `^3.17.6` (только живые виджеты дашборда), ECharts `^6.1.0` + `vue-echarts ^8.3.2`, Chart.js `^4.6.2`, `@tanstack/vue-table ^8.21.3`, `@vue-flow/core ^1.48.2`
- **Редактор и терминал:** `@guolao/vue-monaco-editor ^1.6.0`, `xterm ^5.3.0` + `@xterm/addon-fit` + `@xterm/addon-webgl`
- **Утилиты и PWA:** `zod ~3.23.8`, `lucide-vue-next ^1.0.0`, `vue-sonner ^2.0.9`, `qrcode ^1.5.4`, `vue-email ^0.8.11`, `vite-plugin-pwa ^1.3.0`
- **Объём кодовой базы:** 128 файлов `.vue` и 173 файла `.ts`/`.js`/`.mjs` в каталоге `resources/`.
- **Примечание об устаревших зависимостях:** неиспользуемые пакеты `grammy` остаются в `package.json`, а дублирующие файлы маршрутизатора (`resources/js/router/index.js` наряду с активным `index.ts`) сохраняются на время очистки.

## Темы и псевдонимы совместимости CSS

Интерфейс поддерживает режимы **Светлый (Light)**, **Тёмный (Dark)** и **Системный (System)** для четырёх тем оформления. Исторические идентификаторы в JS/Go/БД (`neon_blue`, `midnight`) отличаются от канонических имён CSS (`neon-blue`, `nebula`), поэтому `resources/css/themes.css` теперь содержит соответствующие псевдонимы селекторов для тёмного и светлого режимов:

| Источник | Идентификаторы тем |
| --- | --- |
| `resources/css/themes.css` (`data-theme="..."` + `data-mode="light"`) | `neon-blue` (псевдоним `neon_blue`), `nebula` (псевдоним `midnight`), `forest`, `sunset` |
| `resources/js/theme/themeCatalog.js`, `ThemeEngine.js`, `core-go/.../branding/application/service.go`, миграция `0003` | `neon_blue`, `midnight`, `forest`, `sunset` |

Переключение светлой/тёмной темы в интерфейсе работает в штатном режиме. Стилизация без мерцания (zero-flash) для светлого и тёмного режимов активна на странице `/login` (`a8d7e8e`).

## Локализация (`resources/locales/`)

- **Локали:** `en` (английская), `ru` (русская), `uk` (украинская)
- **Структура:** `resources/locales/{en,ru,uk}/{core,modules}/*.json` (всего 91 файл, **5 249 действующих конечных ключей**, 26 сгенерированных бандлов на локаль с полным паритетом).
- **Загрузчик времени выполнения:** `resources/js/plugins/i18n.ts` лениво загружает `./locales/{ru,en,uk}.ts`.

## Шаблоны писем (`resources/emails/`)

Компилируются в шаблоны Go (HTML/text), используемые `novus-id` и `novus-panel`:

```bash
npm run emails:compile   # executes resources/emails/compile-go-templates.mjs
```

5 встроенных шаблонов охватывают оповещения безопасности, OTP/подтверждение, восстановление пароля и уведомления об учётной записи.

## Отложенные фронтенд-модули

Каталоги Vue и записи маршрутизатора существуют для `Bots` (`/services/bots`), `Loader` (`/network/loader-studio`) и `Matrices` (`/matrices`), но все три **исключены из `NAV_GROUPS`** в `AppShell.vue` и не имеют активных маршрутов в Go-бэкенде.
