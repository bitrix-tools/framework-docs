---
title: Получить имя типа записи ExceptionHandlerLog::logTypeToString
description: Статический метод ExceptionHandlerLog::logTypeToString возвращает имя константы типа записи журнала. Для неизвестного типа возвращает UNKNOWN.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `ExceptionHandlerLog::logTypeToString` возвращает имя константы типа записи. Журнал использует его, чтобы записать тип текстом, например в поле сообщения.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandlerLog`:

```php
public static function logTypeToString($logType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| logType\* | `int` | Задает тип записи — одну из констант класса из раздела [Константы типов записей](index.md#log-types) |

Сигнатура PHP не объявляет тип `logType`.

## Возвращаемое значение

Метод возвращает имя константы строкой: `UNCAUGHT_EXCEPTION`, `CAUGHT_EXCEPTION`, `IGNORED_ERROR`, `LOW_PRIORITY_ERROR`, `ASSERTION` или `FATAL`. Для значения, которого нет среди констант, метод возвращает `UNKNOWN`.

## Примеры

**Пример.** Код выводит имя для каждой константы и для неизвестного значения:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandlerLog;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$types = [
    ExceptionHandlerLog::UNCAUGHT_EXCEPTION,
    ExceptionHandlerLog::CAUGHT_EXCEPTION,
    ExceptionHandlerLog::IGNORED_ERROR,
    ExceptionHandlerLog::LOW_PRIORITY_ERROR,
    ExceptionHandlerLog::ASSERTION,
    ExceptionHandlerLog::FATAL,
    99,
];

foreach ($types as $type)
{
    echo ExceptionHandlerLog::logTypeToString($type) . "\n";
}
```

Код выведет:

```text
UNCAUGHT_EXCEPTION
CAUGHT_EXCEPTION
IGNORED_ERROR
LOW_PRIORITY_ERROR
ASSERTION
FATAL
UNKNOWN
```

## Смотрите также

- [ExceptionHandlerLog::logTypeToLevel](log-type-to-level.md)
- [ExceptionHandlerLog::write](write.md)
- [Константы типов записей](index.md#log-types)
