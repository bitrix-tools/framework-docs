---
title: Завершить дополнительный замер SqlTrackerQuery::refinishQuery
description: Метод SqlTrackerQuery::refinishQuery прибавляет к времени запроса время с последнего вызова restartQuery и учитывает его в общем времени трассировщика.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::refinishQuery` завершает отсчет, который начал метод [restartQuery](restart-query.md), и прибавляет прошедшее время к времени запроса и к общему времени трассировщика [`SqlTracker`](../sql-tracker/index.md). Метод [Result::fetchRaw](../../db/result/fetch-raw.md) вызывает его после чтения каждой строки результата.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function refinishQuery()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не заменяет время запроса, а прибавляет к нему время дополнительного замера. Для этого он вызывает метод [addTime](add-time.md).
- Вызывайте метод после метода [restartQuery](restart-query.md). Без этого вызова метод отсчитает время от вызова [startQuery](start-query.md), и время до [finishQuery](finish-query.md) войдет в результат дважды.
- Метод не меняет стек вызовов.

## Примеры

**Пример.** Код выполняет запрос, читает две строки результата и проверяет, увеличилось ли время запроса после чтения. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTracker(true);

try
{
    $result = $connection->query('SELECT 1 AS ID UNION SELECT 2');
    $query = $result->getTrackerQuery();
    $timeBeforeFetch = $query->getTime();

    while ($result->fetch())
    {
        usleep(10000);
    }
}
finally
{
    $connection->stopTracker();
}

echo $query->getTime() > $timeBeforeFetch ? 'fetch time added' : 'no fetch time';
```

Код выведет `fetch time added`.

Метод `fetch` три раза вызвал пару `restartQuery` и `refinishQuery`: для двух строк и для пустого ответа в конце. Пауза `usleep` между вызовами `fetch` не увеличила время запроса, потому что метод `restartQuery` начинает отсчет заново перед каждой строкой.

## Смотрите также

- [SqlTrackerQuery::restartQuery](restart-query.md)
- [Result::getTrackerQuery](../../db/result/get-tracker-query.md)
