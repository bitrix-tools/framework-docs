---
title: Заменить метки в сообщении LogFormatter::format
description: Метод LogFormatter::format заменяет метки {ключ} в сообщении значениями из контекста, сам подставляет дату, хост и разделитель и возвращает готовую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LogFormatter::format` заменяет метки `{ключ}` в сообщении значениями из контекста и возвращает готовую строку. Метод реализует интерфейс [`Bitrix\Main\Diag\LogFormatterInterface`](../log-formatter-interface/index.md).

Логгер [Logger](../logger/index.md) вызывает метод сам перед каждой записью и передает сообщение и контекст из [Logger::log](../logger/log.md). Прямой вызов нужен, чтобы получить строку без логгера.

Сигнатура метода в классе `Bitrix\Main\Diag\LogFormatter`:

```php
public function format($message, array $context = []): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| message\* | `mixed` | Задает сообщение с метками, например `'Unit {code} not found'`. Если сообщение не строка, метод приводит его к строке по правилам для значений контекста |
| context | `array` | Задает значения меток. Ключ — имя метки без скобок. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает сообщение, в котором заменил метки значениями из контекста.

## Особенности

- Если в контексте нет ключей `delimiter`, `date` и `host`, метод добавляет их сам. Значения по умолчанию — в разделе [Метки сообщения](index.md#placeholders).
- Если для метки в контексте нет ключа, метод оставляет ее в сообщении как есть.
- Метод заменяет все метки за один проход функцией `strtr`. Метка внутри подставленного значения остается без замены.
- Метод приводит к строке каждое значение контекста, даже если метки для него нет в сообщении. Например, метод всегда форматирует исключение в ключе `exception`.
- Для исключения в ключе `exception` метод выводит несколько строк. Это класс в квадратных скобках, для `ErrorException` — имя уровня из [severityToString](severity-to-string.md), затем сообщение с кодом в скобках, SQL-запрос для `Bitrix\Main\DB\SqlQueryException`, файл и номер строки. Каждая строка заканчивается переводом строки.
- Метод форматирует стек вызовов в ключе `trace`, только если значение — массив. Формат аргументов задает [конструктор](construct.md).

## Примеры

**Пример 1.** Код подставляет в сообщение строку, число, логическое значение и `null`. Метка `{unit}` остается без замены, потому что ключа `unit` в контексте нет:

```php
<?php
use Bitrix\Main\Diag\LogFormatter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$formatter = new LogFormatter();

echo $formatter->format('Rate {code}={rate}, active={active}, parent={parent}, unit={unit}', [
    'code' => 'kg',
    'rate' => -1.5,
    'active' => true,
    'parent' => null,
]);
```

Код выведет `Rate kg=-1.5, active=true, parent=NULL, unit={unit}`.

**Пример 2.** Код форматирует исключение `ErrorException`. Код передает файл и строку в конструктор исключения, чтобы вывод не зависел от пути к примеру:

```php
<?php
use Bitrix\Main\Diag\LogFormatter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$exception = new \ErrorException('Division by zero', 0, E_WARNING, '/local/php_interface/init.php', 12);

echo (new LogFormatter())->format("{exception}{delimiter}\n", ['exception' => $exception]);
```

Код выведет:

```text
[ErrorException] E_WARNING
Division by zero (0)
/local/php_interface/init.php:12
----------
```

## Смотрите также

- [LogFormatter::__construct](construct.md)
- [Logger::log](../logger/log.md)
- [Logger::setFormatter](../logger/set-formatter.md)
