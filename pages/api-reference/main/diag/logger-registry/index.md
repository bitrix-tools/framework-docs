---
title: LoggerRegistry — реестр включенных журналов
description: "Класс Bitrix\\Main\\Diag\\LoggerRegistry хранит признак, включен ли журнал по его идентификатору. Признак лежит в настройках модуля loggers, а фабрика LoggerFactory проверяет его перед созданием журнала."
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `LoggerRegistry` хранит, включен ли журнал с заданным идентификатором. По этому признаку фабрика [LoggerFactory](../logger-factory/index.md) решает, создавать ли журнал: метод [LoggerFactory::createById](../logger-factory/create-by-id.md) проверяет реестр, если параметр проверки не отключили.

Реестр нужен, чтобы включать и выключать журналы без правки `.settings.php`. Прикладной код редко вызывает его напрямую: чаще журнал включает администратор настройкой модуля. Своим кодом реестр используют, когда приложение управляет журналами само.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [enable](enable.md) | Включает журнал по идентификатору | |
| [disable](disable.md) | Выключает журнал по идентификатору | |
| [isEnabled](is-enabled.md) | Проверяет, включен ли журнал | |
| [getEnabledLoggersIds](get-enabled-loggers-ids.md) | Возвращает идентификаторы включенных журналов | |

## Особенности

- Признак хранится в настройке модуля `loggers` методом [Option](../../config/option/index.md). Имя настройки — `logger_is_enabled_<идентификатор>`, значение — `Y`.
- Класс не пишет значение `N`. Метод [disable](disable.md) удаляет настройку, а метод [isEnabled](is-enabled.md) сравнивает значение строго с `Y`.
- Метод [getEnabledLoggersIds](get-enabled-loggers-ids.md) объявляет тип `iterable`, но возвращает массив идентификаторов.

## Смотрите также

- [LoggerFactory::createById](../logger-factory/create-by-id.md)
- [LoggerFactory::__construct](../logger-factory/construct.md)
- [Logger](../logger/index.md)
- [Option::set](../../config/option/set.md)
