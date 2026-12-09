---
title: Разработка с ИИ-агентами
description: 'Как подключить к ИИ-агенту правила Bitrix Best Practice: состав набора, установка и работа с правилами.'
---

ИИ-агенты могут писать и проверять код на Bitrix Framework. Чтобы агент верно выбирал классы и подходы фреймворка, можно подключить к нему набор правил [Bitrix Best Practice](https://github.com/bitrix-tools/best-practice).

Правила подсказывают агенту, какой API выбрать для задачи. Еще они описывают, как писать код на Bitrix Framework и как его проверять. Репозиторий развивается отдельно от документации, поэтому правила дополняют ее, но не заменяют. Поведение классов и методов сверяйте со статьями документации и [справочником API](https://docs.1c-bitrix.ru/api-reference/).

## Что входит в набор

Правила поставляются как скиллы — инструкции, которые агент загружает под задачу. Скилл содержит перечень файлов правил и условия, когда открывать каждый файл. Агент открывает только файлы, которые относятся к текущей задаче, и экономит контекст.

В наборе два скилла:

-  `bitrix-best-practice-core` — базовые механизмы фреймворка,

-  `bitrix-best-practice-sql` — работа с базой данных и ORM.

Таблица сопоставляет темы правил со статьями документации.

| Скилл | Темы правил | Статьи документации |
|---|---|---|
| `bitrix-best-practice-core` | Контроллеры, роутинг, запрос и ответ | [Контроллеры](../framework/controllers.md), [Роутинг](../framework/routing.md), [Request и Response](../framework/request-response.md) |
| `bitrix-best-practice-core` | Валидация, результат и ошибки, команды на основе `CommandInterface` | [Валидация](../framework/validation.md), [Результат работы и ошибки](../framework/results-and-errors.md) |
| `bitrix-best-practice-core` | Service Locator, события, кеш, временное хранение данных | [Service Locator](../framework/service-locator.md), [События](../framework/events.md), [Кеширование](../performance/caching.md), [Временное хранение](../framework/storage.md) |
| `bitrix-best-practice-core` | Дата и время, логирование, UUID, геолокация | [Дата и время](../advanced/datetime.md), [Логгеры](../advanced/logger.md), [Идентификатор UUID](../advanced/uuid.md), [Геолокация](../advanced/geolocation.md) |
| `bitrix-best-practice-core` | HTTP-клиент, JWT, URI, JSON | [HTTP-клиент](../advanced/http-client.md), [JWT](../security/jwt.md), справочник API — [Uri](../api-reference/main/web/uri/index.md), [Json](../api-reference/main/web/json/index.md) |
| `bitrix-best-practice-core` | Подключение модулей, параметры модулей в `Option` | [Автозагрузка классов](../framework/autoloading.md), [Архитектура модулей](../modules/architecture.md), справочник API — [Option](../api-reference/main/config/option/index.md) |
| `bitrix-best-practice-sql` | Выполнение SQL-запросов, транзакции | [Выполнение запросов](../database/query-execution.md), [Транзакции](../database/transactions.md) |
| `bitrix-best-practice-sql` | Описание ORM-класса, объекты и коллекции, выборки, запись | [Концепция ORM](../orm/orm-concepts.md), [Объекты](../orm/objects.md), [Коллекции](../orm/collections.md), [Выборка данных](../orm/querying-data.md), [Операции с сущностями и события](../orm/entity-operations.md) |

## Установить набор

Набор распространяется двумя способами — как плагин и как отдельные скиллы. Для каждого агента выберите один способ, иначе скиллы продублируются.

Если агент поддерживает плагины, отправьте ему сообщение:

```txt
Установи плагин из https://github.com/bitrix-tools/best-practice.
```

Если агент не поддерживает плагины, установите скиллы утилитой `skills`:

```bash prompt="$"
$ npx skills add bitrix-tools/best-practice
```

После установки проверьте, что в списке плагинов или скиллов агента появились `bitrix-best-practice-core` и `bitrix-best-practice-sql`.

Команды для конкретных агентов и параметры установки опубликованы в [README репозитория](https://github.com/bitrix-tools/best-practice#readme).

## Писать код с правилами набора

Скилл подключается по описанию задачи. При правке контроллера агент открывает правила для контроллеров, а при работе с ORM — правила скилла `bitrix-best-practice-sql`. Чтобы агент нашел нужные правила, называйте в запросе класс или область фреймворка. Например:

-  «Напиши контроллер с валидацией входных параметров»,

-  «Перепиши выборку с массива фильтра на построитель запросов ORM»,

-  «Проверь код модуля на использование классического API там, где есть замена в D7».

Код агента проверяйте так же, как код разработчика: запускайте его на тестовой установке и сверяйте вызовы с документацией.

## Интеграции через REST API

Для интеграций с Битрикс24 через REST API используйте [MCP-сервер документации REST API](https://apidocs.bitrix24.ru/ai-tools/mcp.html). Сервер передает агенту описания методов, событий и статей документации REST API.
