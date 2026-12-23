---
title: Задать время запроса SqlTrackerQuery::setTime
description: Метод SqlTrackerQuery::setTime заменяет время запроса, пересчитывает общее время трассировщика и возвращает тот же объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setTime` заменяет время запроса. Классический API вызывает его, когда записывает в трассировщик запрос `$DB->Query`.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setTime($time)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| time\* | `float` | Задает время запроса в секундах. Метод приводит значение к числу `float` |

Сигнатура PHP не объявляет тип `time`.

## Возвращаемое значение

Метод возвращает тот же объект `SqlTrackerQuery`, поэтому вызовы можно объединять в цепочку.

## Особенности

Метод пересчитывает общее время трассировщика [`SqlTracker`](../sql-tracker/index.md). Он вычитает прежнее время запроса и прибавляет новое. Поэтому повторный вызов не накапливает время в итогах трассировщика. Чтобы прибавить время, вызовите [addTime](add-time.md).

## Примеры

**Пример.** Код дважды задает время запроса и выводит время запроса и общее время трассировщика:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();
$query = $tracker->getNewTrackerQuery()->setSql('SELECT 1');

$query->setTime(0.5);
$query->setTime(0.2);

echo $query->getTime() . ' s, total ' . $tracker->getTime() . ' s';
```

Код выведет `0.2 s, total 0.2 s`.

## Смотрите также

- [SqlTrackerQuery::getTime](get-time.md)
- [SqlTrackerQuery::addTime](add-time.md)
