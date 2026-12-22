---
title: Проверить ключ через ArrayAccess SqlTrackerQuery::offsetExists
description: Метод SqlTrackerQuery::offsetExists проверяет, поддерживает ли объект запроса ключ массива — BX_STATE, TIME, QUERY, TRACE или NODE_ID. Он реализует isset($query[$offset]).
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::offsetExists` проверяет, поддерживает ли объект ключ массива. Он реализует `isset($query[$offset])`. Ключи сохранились для совместимости с кодом, который читал сведения о запросах классического API как элементы массива.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function offsetExists($offset): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `string` | Задает ключ. Метод приводит значение к строке |

Сигнатура PHP не объявляет тип `offset`.

## Возвращаемое значение

Метод возвращает `true` для ключей `BX_STATE`, `TIME`, `QUERY`, `TRACE` и `NODE_ID`. Для других ключей метод возвращает `false`.

Метод не проверяет значение. Например, `isset($query['TRACE'])` возвращает `true`, даже если объект еще не сохранил стек вызовов. Ключи и методы, которые возвращают их значения, — в разделе [Доступ как к массиву](index.md#array-access).

## Примеры

**Пример.** Код проверяет два ключа у нового объекта запроса:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = (new SqlTracker())->getNewTrackerQuery();

var_dump(isset($query['TRACE']), isset($query['BINDS']));
```

Код выведет:

```text
bool(true)
bool(false)
```

У нового объекта стек вызовов — `null`, но объект поддерживает ключ `TRACE`. Ключа `BINDS` нет.

## Смотрите также

- [SqlTrackerQuery::offsetGet](offset-get.md)
