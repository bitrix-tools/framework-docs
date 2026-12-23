---
title: Получить ключ текущего запроса SqlTracker::key
description: Метод SqlTracker::key возвращает ключ запроса, на который указывает внутренний указатель списка. Ключ — порядковый номер запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::key` возвращает ключ текущего элемента списка запросов. Это часть интерфейса `\Iterator`.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function key(): mixed
```

## Возвращаемое значение

Метод возвращает целочисленный ключ, который начинается с нуля, или `null`, если указатель вышел за пределы списка. Ключ — порядковый номер запроса в списке, а не идентификатор в базе данных.

## Примеры

**Пример.** Код печатает ключ каждого запроса:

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

foreach ($tracker as $key => $query)
{
    echo $key . PHP_EOL;
}
```

Код выведет ключи запросов. Например:

```text
0
1
```

## Смотрите также

- [SqlTracker::current](current.md)
- [SqlTracker::valid](valid.md)
- [SqlTracker::rewind](rewind.md)
