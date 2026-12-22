---
title: Начать дополнительный замер SqlTrackerQuery::restartQuery
description: Метод SqlTrackerQuery::restartQuery начинает новый отсчет времени запроса. Вместе с refinishQuery метод прибавляет к времени запроса время дополнительной работы, например чтения строк.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::restartQuery` начинает новый отсчет времени запроса. Метод [refinishQuery](refinish-query.md) завершает отсчет и прибавляет время к времени запроса. Так метод [Result::fetchRaw](../../db/result/fetch-raw.md) учитывает время чтения каждой строки результата.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function restartQuery()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не меняет время запроса. Время меняет метод [refinishQuery](refinish-query.md).
- Метод не меняет момент начала запроса, который запомнил метод [startQuery](start-query.md). Метод [getQueryStartTime](get-query-start-time.md) возвращает этот момент.

## Примеры

**Пример.** Код замеряет запрос, затем дополнительно замеряет участок, который ждет 0,05 секунды, и выводит время до и после:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();
$query = $tracker->getNewTrackerQuery();

$query->startQuery('SELECT 1');
usleep(100000);
$query->finishQuery(1);
echo round($query->getTime(), 2) . PHP_EOL;

$query->restartQuery();
usleep(50000);
$query->refinishQuery();
echo round($query->getTime(), 2);
```

Код выведет:

```text
0.1
0.15
```

Точное время немного больше и меняется от запуска к запуску, поэтому пример округляет его до двух знаков.

## Смотрите также

- [SqlTrackerQuery::refinishQuery](refinish-query.md)
- [SqlTrackerQuery::addTime](add-time.md)
