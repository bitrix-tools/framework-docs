---
title: Перейти к следующему запросу SqlTracker::next
description: Метод SqlTracker::next переводит внутренний указатель списка запросов на следующий элемент. Это часть интерфейса Iterator.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::next` переводит внутренний указатель списка запросов на следующий элемент. Это часть интерфейса `\Iterator`.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function next(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код вручную перебирает запросы указателем и печатает их число:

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

$count = 0;
for ($tracker->rewind(); $tracker->valid(); $tracker->next())
{
    $count++;
}

echo $count;
```

Код выведет число запросов. Например: `2`.

## Смотрите также

- [SqlTracker::valid](valid.md)
- [SqlTracker::rewind](rewind.md)
- [SqlTracker::current](current.md)
