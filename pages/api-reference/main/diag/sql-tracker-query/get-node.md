---
title: Получить идентификатор узла SqlTrackerQuery::getNode
description: Метод SqlTrackerQuery::getNode возвращает идентификатор узла соединения, на котором выполнен запрос. Для запроса D7 без кластера метод возвращает строку 0.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getNode` возвращает идентификатор узла соединения, на котором выполнен запрос. Тот же идентификатор можно прочитать по ключу `NODE_ID` при доступе к объекту как к массиву. По идентификатору видно, какие запросы ушли на подчиненный сервер базы данных.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getNode()
```

## Возвращаемое значение

Метод возвращает идентификатор узла `string`.

- Для запроса D7 метод [Connection::query](../../db/connection/query.md) записывает идентификатор соединения, которое выполнило запрос. Метод [Connection::getNodeId](../../db/connection/get-node-id.md) возвращает этот идентификатор. Для подключения без кластера это строка `0`.
- Если подчиненные серверы невозможны, классический API записывает `-1`. Если возможны, он записывает идентификатор узла соединения. У основного соединения классического API без кластера идентификатор узла не задан, и тогда метод возвращает пустую строку.
- До вызова [setNode](set-node.md) метод возвращает пустую строку.

## Примеры

**Пример.** Код выполняет запрос и выводит идентификатор узла. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTracker(true);

try
{
    $result = $connection->query('SELECT 1');
}
finally
{
    $connection->stopTracker();
}

var_dump($result->getTrackerQuery()->getNode());
```

Код выведет `string(1) "0"`.

Сайт примера работает без кластера, поэтому идентификатор — `0`.

## Смотрите также

- [SqlTrackerQuery::setNode](set-node.md)
- [Connection::getNodeId](../../db/connection/get-node-id.md)
