---
title: Получить уровень PSR-3 ExceptionHandlerLog::logTypeToLevel
description: Статический метод ExceptionHandlerLog::logTypeToLevel возвращает уровень PSR-3 для типа записи журнала. Для неизвестного типа возвращает info.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `ExceptionHandlerLog::logTypeToLevel` возвращает уровень PSR-3 для типа записи. Журнал передает этот уровень логгеру, чтобы запись попала в нужную категорию.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandlerLog`:

```php
public static function logTypeToLevel($logType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| logType\* | `int` | Задает тип записи — одну из констант класса из раздела [Константы типов записей](index.md#log-types) |

Сигнатура PHP не объявляет тип `logType`.

## Возвращаемое значение

Метод возвращает строковую константу `Psr\Log\LogLevel`: `error`, `warning` или `critical`. Для значения, которого нет среди констант, метод возвращает `info`.

## Примеры

**Пример.** Код выводит уровень для каждой константы и для неизвестного значения:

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
    echo ExceptionHandlerLog::logTypeToLevel($type) . "\n";
}
```

Код выведет:

```text
error
error
error
warning
critical
critical
info
```

## Смотрите также

- [ExceptionHandlerLog::logTypeToString](log-type-to-string.md)
- [ExceptionHandlerLog::write](write.md)
- [Константы типов записей](index.md#log-types)
