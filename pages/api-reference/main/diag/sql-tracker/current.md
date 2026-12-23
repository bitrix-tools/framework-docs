---
title: Получить текущий запрос SqlTracker::current
description: Метод SqlTracker::current возвращает объект запроса, на который указывает внутренний указатель списка. Это часть интерфейса Iterator.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::current` возвращает объект запроса, на который указывает внутренний указатель списка. Это часть интерфейса `\Iterator`, поэтому в `foreach` метод вызывается сам.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function current(): mixed
```

## Возвращаемое значение

Метод возвращает объект [`Bitrix\Main\Diag\SqlTrackerQuery`](../sql-tracker-query/index.md) или `false`, если указатель вышел за пределы списка. Порядок запросов совпадает с порядком выполнения.

## Примеры

**Пример.** Код обходит трекер и печатает время каждого запроса строкой:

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
}
finally
{
    $connection->stopTracker();
}

$tracker->rewind();
$query = $tracker->current();

if ($query !== false)
{
    echo get_class($query);
}
```

Код выведет `Bitrix\Main\Diag\SqlTrackerQuery`.

## Смотрите также

- [SqlTracker::rewind](rewind.md)
- [SqlTracker::key](key.md)
- [SqlTracker::next](next.md)
- [SqlTracker::valid](valid.md)
