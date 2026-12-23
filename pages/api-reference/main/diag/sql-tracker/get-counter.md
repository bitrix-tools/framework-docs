---
title: Получить число запросов SqlTracker::getCounter
description: Метод SqlTracker::getCounter возвращает число запросов, которые собрал трекер с момента создания или последнего сброса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::getCounter` возвращает число запросов, которые собрал трекер.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function getCounter()
```

## Возвращаемое значение

Метод возвращает целое число запросов. После [reset](reset.md) и у нового трекера это `0`.

## Особенности

- Счетчик увеличивается в [getNewTrackerQuery](get-new-tracker-query.md), то есть на каждый новый объект запроса.
- Метод [addTime](add-time.md) счетчик не меняет.

## Примеры

**Пример.** Код выполняет два запроса и печатает счетчик:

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

echo $tracker->getCounter();
```

Код выведет число запросов. Например: `2`.

## Смотрите также

- [SqlTracker::getTime](get-time.md)
- [SqlTracker::getQueries](get-queries.md)
- [SqlTracker::reset](reset.md)
