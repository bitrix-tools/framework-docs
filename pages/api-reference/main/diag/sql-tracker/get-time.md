---
title: Получить общее время запросов SqlTracker::getTime
description: Метод SqlTracker::getTime возвращает общее время всех собранных запросов в секундах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::getTime` возвращает общее время собранных запросов в секундах.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function getTime()
```

## Возвращаемое значение

Метод возвращает время как `float` в секундах. Значение складывается из вызовов [addTime](add-time.md), то есть из времени отдельных запросов. После [reset](reset.md) и у нового трекера это `0.0`.

## Примеры

**Пример.** Код выполняет запрос и проверяет, что время больше нуля:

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

var_dump($tracker->getTime() > 0);
```

Код выведет `bool(true)`: запрос занял больше нуля секунд.

## Смотрите также

- [SqlTracker::getCounter](get-counter.md)
- [SqlTracker::addTime](add-time.md)
