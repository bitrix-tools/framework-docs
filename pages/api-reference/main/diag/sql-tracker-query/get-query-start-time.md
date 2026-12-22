---
title: Получить момент начала запроса SqlTrackerQuery::getQueryStartTime
description: Метод SqlTrackerQuery::getQueryStartTime возвращает момент начала запроса — метку времени Unix в секундах с долями секунды. До начала запроса метод возвращает 0.0.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getQueryStartTime` возвращает момент начала запроса. По моментам начала видно, в каком порядке и с какими паузами код выполнял запросы. Модуль Монитор производительности (`perfmon`) сохраняет этот момент в статистике запросов.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getQueryStartTime()
```

## Возвращаемое значение

Метод возвращает метку времени Unix в секундах с долями секунды `float`. До вызова [startQuery](start-query.md) или [setQueryStartTime](set-query-start-time.md) метод возвращает `0.0`.

- Для запроса D7 метод [startQuery](start-query.md) запоминает момент перед отправкой запроса в базу данных.
- Для запроса классического API `$DB->Query` метод [setQueryStartTime](set-query-start-time.md) задает момент.

Методы [restartQuery](restart-query.md), [refinishQuery](refinish-query.md) и [finishQuery](finish-query.md) не меняют момент начала. Поэтому чтение строк результата не сдвигает его.

При доступе к объекту как к массиву ключа для момента начала нет.

## Примеры

**Пример.** Код выполняет два запроса с паузой между ними и выводит, через сколько секунд после первого запроса начался каждый. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$tracker = $connection->startTracker(true);

try
{
    $connection->query('SELECT 1');
    usleep(100000);
    $connection->query('SELECT 2');
}
finally
{
    $connection->stopTracker();
}

$queries = $tracker->getQueries();
$firstStart = $queries[0]->getQueryStartTime();

foreach ($queries as $query)
{
    printf("%s: +%.1f s\n", $query->getSql(), $query->getQueryStartTime() - $firstStart);
}
```

Код выведет:

```text
SELECT 1: +0.0 s
SELECT 2: +0.1 s
```

Точная пауза немного больше 0,1 секунды и меняется от запуска к запуску, поэтому пример выводит один знак после запятой.

## Смотрите также

- [SqlTrackerQuery::setQueryStartTime](set-query-start-time.md)
- [SqlTrackerQuery::startQuery](start-query.md)
- [SqlTrackerQuery::getTime](get-time.md)
