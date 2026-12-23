---
title: Начать обход запросов SqlTracker::rewind
description: Метод SqlTracker::rewind переводит внутренний указатель списка запросов на первый элемент. Вызывается при начале обхода в foreach.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::rewind` переводит указатель списка запросов на первый элемент. Это часть интерфейса `\Iterator`, поэтому метод вызывается сам при начале обхода.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function rewind(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код дважды обходит трекер и печатает число итераций:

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

foreach ($tracker as $query)
{
}

$count = 0;
foreach ($tracker as $query)
{
    $count++;
}

echo $count . PHP_EOL;
echo $tracker->getCounter();
```

Код выведет число запросов за второй обход и счетчик трекера — оба значения совпадают. Например:

```text
1
1
```

## Смотрите также

- [SqlTracker::current](current.md)
- [SqlTracker::valid](valid.md)
- [SqlTracker::getQueries](get-queries.md)
