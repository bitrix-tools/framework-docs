---
title: Удалить значение через ArrayAccess SqlTrackerQuery::offsetUnset
description: Метод SqlTrackerQuery::offsetUnset ничего не делает. Вызов unset($query[$offset]) не меняет объект запроса и не выдает ошибку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::offsetUnset` реализует `unset($query[$offset])`, но ничего не делает. Объект не меняется, и PHP не выдает ошибку.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function offsetUnset($offset): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `mixed` | Задает ключ. Метод не использует значение |

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код удаляет ключ `QUERY` и выводит текст запроса:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = (new SqlTracker())->getNewTrackerQuery()->setSql('SELECT 1');

unset($query['QUERY']);

echo $query['QUERY'];
```

Код выведет `SELECT 1`.

Вызов `unset` не изменил текст запроса.

## Смотрите также

- [SqlTrackerQuery::offsetSet](offset-set.md)
- [SqlTrackerQuery::offsetGet](offset-get.md)
