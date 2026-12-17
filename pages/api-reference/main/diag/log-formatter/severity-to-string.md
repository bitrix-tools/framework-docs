---
title: Получить имя уровня ошибки LogFormatter::severityToString
description: Статический метод LogFormatter::severityToString возвращает имя константы уровня ошибки PHP, например E_WARNING, по его числовому значению.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `LogFormatter::severityToString` возвращает имя константы уровня ошибки PHP по его числу, например `E_WARNING` для `2`. Форматтер вызывает метод, когда выводит исключение `ErrorException` из метки `{exception}`.

Метод `ExceptionHandlerFormatter::severityToString` отмечен как `@deprecated` и вызывает этот метод.

Сигнатура метода в классе `Bitrix\Main\Diag\LogFormatter`:

```php
public static function severityToString($severity)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| severity\* | `int` | Задает уровень ошибки, например `E_WARNING` или результат метода `getSeverity` исключения `ErrorException` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку с именем константы `E_ERROR`, `E_WARNING`, `E_PARSE`, `E_NOTICE`, `E_CORE_ERROR`, `E_CORE_WARNING`, `E_COMPILE_ERROR`, `E_COMPILE_WARNING`, `E_USER_ERROR`, `E_USER_WARNING`, `E_USER_NOTICE`, `E_RECOVERABLE_ERROR`, `E_DEPRECATED` или `E_USER_DEPRECATED`. Для числа `30719` метод возвращает `E_ALL`, для остальных чисел — `UNKNOWN`.

## Особенности

- Метод не разбирает сумму уровней. Для `E_WARNING | E_NOTICE` метод возвращает `UNKNOWN`.
- Метод возвращает `E_ALL` только для числа `30719`. В PHP 8.0–8.3 константа `E_ALL` равна `32767`, поэтому для нее метод возвращает `UNKNOWN`. В PHP 8.4 константа `E_ALL` равна `30719`, и метод возвращает `E_ALL`.
- Уровня `E_STRICT` со значением `2048` в списке нет. Для него метод возвращает `UNKNOWN`.
- Метод сравнивает значения нестрого, поэтому строка `'2'` тоже подходит и дает `E_WARNING`.

## Примеры

**Пример.** Код получает имена трех уровней и суммы двух уровней:

```php
<?php
use Bitrix\Main\Diag\LogFormatter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach ([E_WARNING, E_USER_DEPRECATED, E_ALL, E_WARNING | E_NOTICE] as $severity)
{
    echo $severity . ' — ' . LogFormatter::severityToString($severity) . PHP_EOL;
}
```

Код выведет:

```text
2 — E_WARNING
16384 — E_USER_DEPRECATED
32767 — UNKNOWN
10 — UNKNOWN
```

Вывод — для PHP 8.2. В PHP 8.4 третья строка будет `30719 — E_ALL`.

## Смотрите также

- [LogFormatter::format](format.md)
