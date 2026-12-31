---
id: knowledge-base-index
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 1
status: active
version: 0.12.1-dev
title: База знаний NOVUS-OS (А–Я)
description: Кросс-проектная энциклопедия, охватывающая все термины, матрицы архитектуры, порты, пути, базовую совместимость, FAQ, коды ошибок, регламенты и известные ограничения по panel-core, agent-core, installer и modules.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/index.md
managed_by: sync_private_docs
---
# База знаний NOVUS-OS (А–Я)

Кросс-репозиторный справочный центр по **`panel-core` (`0.12.1-dev`)**, **`agent-core` (`v0.8.1-dev`)**, **`installer` (`v0.2.4-dev`)** и **`modules` (`SGC-NOVUS/modules`)**.

| Статья базы знаний | Что вы найдёте внутри |
| --- | --- |
| [Глоссарий (А–Я)](glossary.md) | Алфавитные определения каждого идентификатора NOVUS-OS, криптографического объекта, роли, режима и концепции рантайма |
| [Сводные матрицы](matrices.md) | Таблицы на одной странице для версий совместимости, портов/UFW, путей файловой системы хоста, юнитов systemd, пользователей, профилей ресурсов, ролей и инструментов CLI |
| [Устранение неполадок и реестр кодов ошибок](../TROUBLESHOOTING.md) | Точные коды ошибок и пошаговая диагностика по всем компонентам |
| [FAQ (А–Я)](faq.md) | Часто задаваемые вопросы, сгруппированные по установке, аккаунтам/аутентификации, ролям, серверам/веб-сайтам, базам данных, файлам/резервным копиям, безопасности и обновлениям |
| [Известные ограничения и статус функций](known-limitations.md) | Честный реестр отложенных модулей v1.1, заглушек, функций только для предпросмотра, отключённых флагов и отслеживаемого технического долга |
| [Архитектура системы и диаграммы](../architecture/ARCHITECTURE.md) | Топология и диаграммы последовательности Mermaid для всех 6 критических потоков рантайма |
| [Библиотека регламентов операторов](../operators/README.md) | Регламенты Day-0, Day-1, Day-2, ротации ключей и аварийного восстановления (DR) |
| [Справочник RPC и интентов агента](https://github.com/SGC-NOVUS/agent-core/blob/GO/docs/REFERENCE_RPC_AND_INTENTS.md) | Все 5 gRPC-сервисов (143 RPC) и 167 подписанных методов `ExecuteWebsiteIntent` |
