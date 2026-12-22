---
title: Получить сведение через ArrayAccess SqlTrackerQuery::offsetGet
description: Метод SqlTrackerQuery::offsetGet возвращает сведение о запросе по ключу массива — BX_STATE, TIME, QUERY, TRACE или NODE_ID. Он реализует чтение $query[$offset].
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::offsetGet` возвращает сведение о запросе по ключу массива. Он реализует чтение `$query[$offset]`. Так панель отладки читает этап страницы и время запроса через `$query['BX_STATE']` и `$query['TIME']`. В новом коде вызывайте методы объекта.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function offsetGet($offset)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `string` | Задает ключ |

Сигнатура PHP не объявляет тип `offset`.

## Возвращаемое значение

Метод возвращает то же значение, что метод объекта для этого ключа:

| Ключ | Метод |
| --- | --- |
| `BX_STATE` | [getState](get-state.md) |
| `TIME` | [getTime](get-time.md) |
| `QUERY` | [getSql](get-sql.md) |
| `TRACE` | [getTrace](get-trace.md) |
| `NODE_ID` | [getNode](get-node.md) |

Для другого ключа метод возвращает `false`. Метод не выдает ошибку или предупреждение PHP.

## Примеры

**Пример.** Код выполняет запрос и читает сведения о нем по ключам массива. Блок `finally` останавливает отслеживание:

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

$query = $result->getTrackerQuery();

var_dump($query['QUERY'], $query['NODE_ID'], $query['BINDS']);
```

Код выведет:

```text
string(8) "SELECT 1"
string(1) "0"
bool(false)
```

Ключа `BINDS` нет, поэтому метод вернул `false`. Метод [getBinds](get-binds.md) возвращает параметр `binds`.

## Смотрите также

- [SqlTrackerQuery::offsetExists](offset-exists.md)
- [SqlTrackerQuery::getSql](get-sql.md)
