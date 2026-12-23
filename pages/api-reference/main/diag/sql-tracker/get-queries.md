---
title: Получить список запросов SqlTracker::getQueries
description: Метод SqlTracker::getQueries возвращает массив объектов SqlTrackerQuery, которые собрал трекер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::getQueries` возвращает список объектов запросов, которые собрал трекер.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function getQueries()
```

## Возвращаемое значение

Метод возвращает массив объектов [`Bitrix\Main\Diag\SqlTrackerQuery`](../sql-tracker-query/index.md). У нового трекера и после [reset](reset.md) массив пустой.

## Особенности

- Массив можно обойти и перебрать трекер в `foreach`: класс реализует `\Iterator` над тем же списком.
- Метод отдает сам список, поэтому трекер обходят и через [current](current.md), [key](key.md), [next](next.md).
- Текст, время и стек вызовов запроса метод не форматирует: их отдают методы объекта запроса.

## Примеры

**Пример.** Код собирает два запроса и печатает тексты из списка:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$tracker = $connection->startTracker(true);

try
{
    $connection->queryScalar('SELECT COUNT(*) FROM ' . UserTable::getTableName());
    $connection->queryScalar('SELECT MAX(ID) FROM ' . UserTable::getTableName());
}
finally
{
    $connection->stopTracker();
}

foreach ($tracker->getQueries() as $query)
{
    echo $query->getSql() . PHP_EOL;
}
```

Код выведет тексты запросов. Например:

```text
SELECT COUNT(*) FROM b_user
LIMIT 0, 1

SELECT MAX(ID) FROM b_user
LIMIT 0, 1
```

## Смотрите также

- [SqlTracker::getCounter](get-counter.md)
- [SqlTracker::current](current.md)
- [SqlTracker::__construct](construct.md)
