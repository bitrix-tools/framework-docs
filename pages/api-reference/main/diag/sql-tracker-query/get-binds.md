---
title: Получить параметр binds SqlTrackerQuery::getBinds
description: Метод SqlTrackerQuery::getBinds возвращает массив binds, который код передал в запрос, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getBinds` возвращает массив `binds`, который код передал в запрос. Назначение параметра — в статье [Выполнение запросов](../../../../database/query-execution.md#binds).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getBinds()
```

## Возвращаемое значение

Метод возвращает массив `array` или `null`.

- Если код передал массив `binds`, метод возвращает этот массив.
- Если код не передал массив в метод [Connection::query](../../db/connection/query.md), метод возвращает пустой массив. Для запросов ORM метод тоже возвращает пустой массив.
- Если код вызвал метод [Connection::queryScalar](../../db/connection/query-scalar.md) без массива `binds`, метод возвращает `null`.
- До вызова [startQuery](start-query.md) или [setBinds](set-binds.md) метод возвращает `null`.

## Примеры

**Пример.** Код выполняет запрос с массивом `binds` и без него и выводит результат метода для каждого запроса. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$tracker = $connection->startTracker(true);

try
{
    $connection->query('SELECT 5 AS ID', ['ID' => 5]);
    $connection->query('SELECT 6 AS ID');
    $connection->queryScalar('SELECT 7');
}
finally
{
    $connection->stopTracker();
}

foreach ($tracker->getQueries() as $query)
{
    echo json_encode($query->getBinds()) . PHP_EOL;
}
```

Код выведет:

```text
{"ID":5}
[]
null
```

## Смотрите также

- [SqlTrackerQuery::setBinds](set-binds.md)
- [SqlTrackerQuery::getSql](get-sql.md)
