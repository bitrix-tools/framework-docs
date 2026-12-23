---
title: Создать объект запроса SqlTrackerQuery::__construct
description: Конструктор SqlTrackerQuery создает пустой объект запроса и связывает его с трассировщиком SqlTracker. В список запросов трассировщика объект не попадает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `SqlTrackerQuery::__construct` создает пустой объект запроса и связывает его с трассировщиком [`Bitrix\Main\Diag\SqlTracker`](../sql-tracker/index.md). Обычно код не вызывает конструктор. Метод `SqlTracker::getNewTrackerQuery` создает объект и сразу добавляет его в список запросов трассировщика.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function __construct(SqlTracker $tracker)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tracker\* | `Bitrix\Main\Diag\SqlTracker` | Задает трассировщик. Объект прибавляет к его общему времени время запроса и берет у него глубину стека вызовов |

## Возвращаемое значение

Конструктор ничего не возвращает.

## Особенности

- Конструктор не добавляет объект в список запросов трассировщика. Метод `SqlTracker::getQueries` не возвращает такой объект, а счетчик `SqlTracker::getCounter` не меняется.
- Объект все равно прибавляет время запроса к общему времени трассировщика. Это делают методы [finishQuery](finish-query.md), [refinishQuery](refinish-query.md), [setTime](set-time.md) и [addTime](add-time.md).
- В новом объекте текст запроса, этап страницы и идентификатор узла — пустые строки, параметр `binds` и стек вызовов — `null`, время и счетчики строк — нули.

## Примеры

**Пример.** Код создает объект конструктором и объект методом `getNewTrackerQuery`, задает обоим время и выводит итоги трассировщика:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;
use Bitrix\Main\Diag\SqlTrackerQuery;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();

$query = new SqlTrackerQuery($tracker);
$query->setSql('SELECT 1')->setTime(0.25);

$tracker->getNewTrackerQuery()->setSql('SELECT 2')->setTime(0.5);

echo $tracker->getCounter() . ' queries, ' . $tracker->getTime() . ' s';
```

Код выведет `1 queries, 0.75 s`.

В список запросов попал только объект из метода `getNewTrackerQuery`. Общее время учитывает оба объекта.

## Смотрите также

- [SqlTrackerQuery::startQuery](start-query.md)
- [Connection::startTracker](../../db/connection/start-tracker.md)
