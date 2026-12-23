---
title: Очистить собранные запросы SqlTracker::reset
description: Метод SqlTracker::reset очищает список запросов, обнуляет общее время и счетчик. Глубину стека и путь файла журнала метод не меняет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::reset` очищает собранные сведения: список запросов, общее время и счетчик.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function reset()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Глубину стека вызовов и путь файла журнала метод не трогает: значения из [конструктора](construct.md) и [startFileLog](start-file-log.md) остаются.
- Метод вызывается из [Connection::startTracker](../../db/connection/start-tracker.md), когда параметр сброса равен `true`.

## Примеры

**Пример.** Код выполняет запрос, очищает трекер и печатает счетчик:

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

echo $tracker->getCounter() . PHP_EOL;
$tracker->reset();
echo $tracker->getCounter();
```

Код выведет число запросов, затем ноль. Например:

```text
1
0
```

## Смотрите также

- [SqlTracker::getCounter](get-counter.md)
- [SqlTracker::getTime](get-time.md)
- [Connection::startTracker](../../db/connection/start-tracker.md)
