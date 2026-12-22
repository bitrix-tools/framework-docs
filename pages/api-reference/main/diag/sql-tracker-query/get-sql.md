---
title: Получить текст запроса SqlTrackerQuery::getSql
description: Метод SqlTrackerQuery::getSql возвращает текст SQL-запроса в том виде, в котором соединение отправило его в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getSql` возвращает текст запроса в том виде, в котором соединение отправило его в базу данных. Тот же текст можно прочитать по ключу `QUERY` при доступе к объекту как к массиву.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getSql()
```

## Возвращаемое значение

Метод возвращает текст запроса `string`. До вызова [startQuery](start-query.md) или [setSql](set-sql.md) метод возвращает пустую строку.

Если код передал в метод [Connection::query](../../db/connection/query.md) ограничение числа строк или вызвал метод [Connection::queryScalar](../../db/connection/query-scalar.md), текст содержит ограничение `LIMIT`, которое добавило соединение.

## Примеры

**Пример.** Код выполняет запрос с ограничением в одну строку и выводит текст запроса. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTracker(true);

try
{
    $result = $connection->query('SELECT 1 AS ID UNION SELECT 2', 1);
}
finally
{
    $connection->stopTracker();
}

echo $result->getTrackerQuery()->getSql();
```

Код выведет:

```text
SELECT 1 AS ID UNION SELECT 2
LIMIT 0, 1
```

Ограничение `LIMIT` в тексте запроса — для MySQL. Соединение с другой базой данных добавляет ограничение в своем синтаксисе.

## Смотрите также

- [SqlTrackerQuery::setSql](set-sql.md)
- [SqlTrackerQuery::getBinds](get-binds.md)
