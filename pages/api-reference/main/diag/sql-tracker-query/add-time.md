---
title: Прибавить время запроса SqlTrackerQuery::addTime
description: Метод SqlTrackerQuery::addTime прибавляет время к времени запроса и к общему времени трассировщика.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::addTime` прибавляет время к времени запроса и к общему времени трассировщика [`SqlTracker`](../sql-tracker/index.md). Метод [refinishQuery](refinish-query.md) вызывает его, чтобы учесть время чтения строк, а классический API — чтобы учесть время чтения строк результата `CDBResult`.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function addTime($time)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| time\* | `float` | Задает время в секундах, которое нужно прибавить. Метод приводит значение к числу `float` |

Сигнатура PHP не объявляет тип `time`.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Классический API не прибавляет время чтения строк к первому запросу `$DB->Query`, который он записал в трассировщик за время выполнения скрипта. Объект `CDBResult` хранит номер запроса в свойстве `SqlTraceIndex` и проверяет его условием `if ($this->SqlTraceIndex)`. У первого запроса номер `0`, и условие не выполняется. Поэтому время такого запроса — только время выполнения.

## Примеры

**Пример.** Код задает время запроса, прибавляет к нему время и выводит время запроса и общее время трассировщика:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();
$query = $tracker->getNewTrackerQuery()->setSql('SELECT 1')->setTime(0.5);

$query->addTime(0.25);

echo $query->getTime() . ' s, total ' . $tracker->getTime() . ' s';
```

Код выведет `0.75 s, total 0.75 s`.

## Смотрите также

- [SqlTrackerQuery::setTime](set-time.md)
- [SqlTrackerQuery::getTime](get-time.md)
