---
title: LogFormatter — форматтер сообщений логгера
description: Класс Bitrix\Main\Diag\LogFormatter заменяет метки {ключ} в сообщении логгера значениями из контекста и превращает дату, исключение и стек вызовов в текст. Логгеры ядра используют его по умолчанию.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `LogFormatter` — форматтер, который логгеры ядра используют по умолчанию. Он заменяет метки `{ключ}` в сообщении значениями из контекста и сам подставляет дату, имя хоста и разделитель. Форматтер превращает исключение и стек вызовов из контекста в читаемый текст. Класс реализует интерфейс [`Bitrix\Main\Diag\LogFormatterInterface`](../log-formatter-interface/index.md).

Если логгеру [Logger](../logger/index.md) не задали форматтер, логгер создает `LogFormatter` без аргументов при первой записи. Если нужно выводить значения аргументов в стеке вызовов, создайте объект сами и передайте его в [Logger::setFormatter](../logger/set-formatter.md). Чтобы изменить формат даты, исключения или разделитель, напишите наследника. Подробнее — в разделе [Как изменить формат](#extend).

Для записи контекста в формате JSON Lines подходит форматтер `Bitrix\Main\Diag\JsonLinesFormatter`.

**Пример.** Логгер [FileLogger](../file-logger/index.md) пишет во временный файл сообщение с метками. Код передает дату в контексте, чтобы вывод не зависел от времени запуска. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\FileLogger;
use Bitrix\Main\Diag\LogFormatter;
use Bitrix\Main\Type\DateTime;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_api_units.log';

try
{
    $logger = new FileLogger($file);
    $logger->setFormatter(new LogFormatter());

    $logger->error("{date} {level}: unit {code} not found\n{delimiter}\n", [
        'code' => 'kg',
        'date' => new DateTime('2026-12-17 10:00:00', 'Y-m-d H:i:s'),
    ]);

    echo file_get_contents($file);
}
finally
{
    if (file_exists($file))
    {
        unlink($file);
    }
}
```

Код выведет:

```text
2026-12-17 10:00:00 error: unit kg not found
----------
```

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает форматтер и задает вывод аргументов в стеке вызовов | |
| [format](format.md) | Заменяет метки в сообщении значениями из контекста | |
| [severityToString](severity-to-string.md) | Возвращает имя константы уровня ошибки PHP по его числу | |

Методы `formatArguments` и `formatArgument` объявлены публичными, но отмечены в коде как `@internal`. Справочник их не описывает.

## Метки сообщения {#placeholders}

Метка — ключ контекста в фигурных скобках без пробелов, например `{code}`. Если для метки в контексте нет ключа, форматтер оставляет ее в сообщении как есть.

Если ключа нет в контексте, форматтер добавляет его сам:

| Метка | Значение по умолчанию |
| --- | --- |
| `{date}` | Текущие дата и время в формате `Y-m-d H:i:s` |
| `{host}` | Значение `$_SERVER['HTTP_HOST']`. Без него — пустая строка, например при запуске из консоли |
| `{delimiter}` | Разделитель записей `----------` |

Логгер [Logger](../logger/index.md) передает в контекст ключ `level` с уровнем сообщения, поэтому в сообщении логгера работает метка `{level}`.

Форматтер приводит значение из контекста к строке так:

| Значение | Результат |
| --- | --- |
| Строка | Строка без изменений |
| Объект `Bitrix\Main\Type\Date` или `DateTime` в ключе `date` | Дата в формате `Y-m-d H:i:s` |
| Объект `Throwable` в ключе `exception` | Класс исключения, сообщение, код, файл и строка. Подробнее — на странице [format](format.md) |
| Массив в ключе `trace` | Стек вызовов, по строке на вызов. Формат аргументов задает [конструктор](construct.md) |
| Другой объект с методом `__toString` | Результат `__toString` |
| Любое другое значение | Результат функции `var_export`, например `true`, `NULL`, `-1.5` или многострочный текст для массива |

## Как изменить формат {#extend}

Наследник может переопределить защищенные методы и константу класса. Метод [format](format.md) сам вызывает эти методы и читает константу.

| Член класса | Что делает | Если не переопределить |
| --- | --- | --- |
| `DELIMITER` | Константа. Значение метки `{delimiter}` по умолчанию. Метод `format` читает ее через `static::DELIMITER` | `----------` |
| `castToString($value, $placeholder = null): string` | Приводит значение к строке. Выбирает способ по типу значения и имени метки, вызывает методы ниже | Работает по таблице из раздела [Метки сообщения](#placeholders) |
| `formatDate(Type\Date $dateTime): string` | Форматирует дату из метки `{date}` | Формат `Y-m-d H:i:s` |
| `formatException(\Throwable $exception): string` | Форматирует исключение из метки `{exception}` | Класс в квадратных скобках, имя уровня для `ErrorException`, сообщение с кодом, SQL-запрос для `Bitrix\Main\DB\SqlQueryException`, файл и строка |
| `formatTrace(array $trace): string` | Форматирует стек вызовов из метки `{trace}` | Строка `#номер: класс->функция(аргументы)`, для статического вызова — `класс::функция`, ниже с табуляцией — файл и строка |
| `formatMixed($value): string` | Форматирует значение, для которого нет особого правила | Результат `var_export($value, true)` |

Защищенные свойства `$showArguments` и `$argMaxChars` хранят аргументы конструктора.

**Пример.** Наследник `DemoLogFormatter` выводит дату в формате `d.m.Y H:i` и меняет разделитель:

```php
<?php
use Bitrix\Main\Diag\LogFormatter;
use Bitrix\Main\Type\Date;
use Bitrix\Main\Type\DateTime;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoLogFormatter extends LogFormatter
{
    protected const DELIMITER = '==========';

    protected function formatDate(Date $dateTime): string
    {
        return $dateTime->format('d.m.Y H:i');
    }
}

$formatter = new DemoLogFormatter();

echo $formatter->format("{date} unit {code} added\n{delimiter}", [
    'code' => 'kg',
    'date' => new DateTime('2026-12-17 10:00:00', 'Y-m-d H:i:s'),
]);
```

Код выведет:

```text
17.12.2026 10:00 unit kg added
==========
```

## Смотрите также

- [Logger::setFormatter](../logger/set-formatter.md)
- [Logger](../logger/index.md)
- [FileLogger](../file-logger/index.md)
- [LoggerFactory](../logger-factory/index.md)
- [Логгеры](../../../../advanced/logger.md)
