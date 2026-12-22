---
title: Получить время запроса SqlTrackerQuery::getTime
description: Метод SqlTrackerQuery::getTime возвращает время запроса в секундах вместе со временем чтения строк результата.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getTime` возвращает время запроса в секундах. То же время можно прочитать по ключу `TIME` при доступе к объекту как к массиву. Метод `SqlTracker::getTime` возвращает сумму времени всех запросов трассировщика.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getTime()
```

## Возвращаемое значение

Метод возвращает время в секундах `float`. До вызова [finishQuery](finish-query.md), [setTime](set-time.md) или [addTime](add-time.md) метод возвращает `0.0`.

Для запроса D7 время складывается из двух частей:

- время выполнения — от вызова [startQuery](start-query.md) до вызова [finishQuery](finish-query.md),
- время чтения каждой строки результата методами `fetch`, `fetchAll` и `fetchRaw` — его прибавляет метод [refinishQuery](refinish-query.md).

## Примеры

**Пример.** Код выполняет три запроса и выводит самый долгий. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$tracker = $connection->startTracker(true);

try
{
    $connection->query('SELECT 1');
    $connection->query('SELECT SLEEP(0.1)');
    $connection->query('SELECT 2');
}
finally
{
    $connection->stopTracker();
}

$queries = $tracker->getQueries();
usort($queries, fn($a, $b) => $b->getTime() <=> $a->getTime());

printf('%s, %.1f s', $queries[0]->getSql(), $queries[0]->getTime());
```

Код выведет `SELECT SLEEP(0.1), 0.1 s`.

Точное время немного больше 0,1 секунды и меняется от запуска к запуску, поэтому пример выводит один знак после запятой.

## Смотрите также

- [SqlTrackerQuery::setTime](set-time.md)
- [SqlTrackerQuery::addTime](add-time.md)
- [SqlTrackerQuery::refinishQuery](refinish-query.md)
