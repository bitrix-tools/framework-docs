---
title: Завершить замер запроса SqlTrackerQuery::finishQuery
description: Метод SqlTrackerQuery::finishQuery рассчитывает время запроса от вызова startQuery, сохраняет стек вызовов и прибавляет время к общему времени трассировщика.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::finishQuery` завершает замер, который начал метод [startQuery](start-query.md). Метод рассчитывает время запроса, сохраняет стек вызовов и прибавляет время к общему времени трассировщика [`SqlTracker`](../sql-tracker/index.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function finishQuery($skip = 3)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| skip | `int` | Задает, сколько первых элементов стека вызовов пропустить. По умолчанию — `3` |

Сигнатура PHP не объявляет тип `skip`.

Значение по умолчанию подходит для вызова из реализации соединения. Метод пропускает вызов функции, которая собирает стек, вызов `finishQuery` и вызов `queryInternal`. Первым элементом стека становится вызов [Connection::query](../../db/connection/query.md). Если вызываете метод из своего кода, передайте `1`. Тогда первым элементом станет вызов `finishQuery`.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод заменяет время запроса разницей между текущим моментом и вызовом [startQuery](start-query.md) или [restartQuery](restart-query.md), если тот был позже.
- При каждом вызове метод прибавляет время запроса к общему времени трассировщика и не вычитает прежнее. Если вызвать `startQuery` и `finishQuery` для одного объекта дважды, общее время учтет оба замера, а время запроса — только последний.
- Метод `SqlTracker::getDepthBackTrace` задает глубину стека, по умолчанию — 10 элементов. Метод `finishQuery` не собирает аргументы функций. Подробнее — в разделе [Стек вызовов](index.md#trace).
- Если у трассировщика включена запись в файл методом `SqlTracker::startFileLog`, метод дописывает в файл текст запроса, время и стек вызовов.

## Примеры

**Пример.** Код замеряет участок своего кода как запрос и выводит время и функцию первого элемента стека:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();
$query = $tracker->getNewTrackerQuery();

$query->startQuery('SELECT 1');
usleep(100000);
$query->finishQuery(1);

$trace = $query->getTrace();

echo round($query->getTime(), 1) . ' s, ' . count($trace) . ' frame: ' . $trace[0]['function'];
```

Код выведет `0.1 s, 1 frame: finishQuery`.

Скрипт примера вызывает `finishQuery` на верхнем уровне, поэтому в стеке один элемент. Точное время немного больше 0,1 секунды и меняется от запуска к запуску.

## Смотрите также

- [SqlTrackerQuery::startQuery](start-query.md)
- [SqlTrackerQuery::getTrace](get-trace.md)
- [SqlTrackerQuery::getTime](get-time.md)
