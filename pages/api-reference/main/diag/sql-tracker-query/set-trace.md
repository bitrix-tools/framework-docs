---
title: Задать стек вызовов SqlTrackerQuery::setTrace
description: Метод SqlTrackerQuery::setTrace сохраняет стек вызовов запроса без объектов и вложенных массивов и возвращает тот же объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setTrace` задает стек вызовов запроса. Перед сохранением метод убирает из стека объекты и вложенные массивы, чтобы стек не держал их в памяти. Классический API вызывает метод, когда записывает в трассировщик запрос `$DB->Query`.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setTrace(?array $trace = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| trace | `array`, `null` | Задает стек вызовов в формате функции `debug_backtrace`. По умолчанию — `null`. Тогда метод сохраняет пустой массив |

## Возвращаемое значение

Метод возвращает тот же объект `SqlTrackerQuery`, поэтому вызовы можно объединять в цепочку.

## Особенности

- Если передать `null`, метод [getTrace](get-trace.md) возвращает пустой массив, а не `null`.
- Метод обрабатывает каждый элемент стека по правилам из раздела [Стек вызовов](index.md#trace). В элементе остаются ключи `file`, `line`, `class`, `type`, `function` и `args`. Вместо объекта в аргументах остается имя класса, вместо `null` — строка `NULL`, вместо вложенного массива второго уровня — строка `array`.
- Метод не ограничивает глубину стека. Чтобы ограничить ее, передайте результат `Bitrix\Main\Diag\Helper::getBackTrace` с нужной глубиной.

## Примеры

**Пример.** Код задает стек из одного вызова с разными аргументами и выводит, что сохранил объект:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;
use Bitrix\Main\Type\Date;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = (new SqlTracker())->getNewTrackerQuery();

$query->setTrace([
    [
        'line' => 7,
        'function' => 'importUnits',
        'object' => new \stdClass(),
        'args' => [5, 'kg', null, new Date(), ['g', [1, 2]]],
    ],
]);

$frame = $query->getTrace()[0];

var_dump(array_keys($frame), $frame['file'], $frame['args']);
```

Код выведет:

```text
array(6) {
  [0]=>
  string(4) "file"
  [1]=>
  string(4) "line"
  [2]=>
  string(5) "class"
  [3]=>
  string(4) "type"
  [4]=>
  string(8) "function"
  [5]=>
  string(4) "args"
}
NULL
array(5) {
  [0]=>
  int(5)
  [1]=>
  string(2) "kg"
  [2]=>
  string(4) "NULL"
  [3]=>
  string(21) "Bitrix\Main\Type\Date"
  [4]=>
  array(2) {
    [0]=>
    string(1) "g"
    [1]=>
    string(5) "array"
  }
}
```

Ключ `object` в стек не попал. Ключа `file` в исходном элементе не было, поэтому метод записал `null`.

## Смотрите также

- [SqlTrackerQuery::getTrace](get-trace.md)
