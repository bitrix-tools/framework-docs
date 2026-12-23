---
title: SqlTracker — трекер SQL-запросов соединения
description: "Класс Bitrix\\Main\\Diag\\SqlTracker собирает сведения о запросах соединения с базой данных: текст, время, стек вызовов и число запросов. Трекер обходят в foreach, потому что класс реализует Iterator."
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `SqlTracker` собирает сведения о SQL-запросах участка кода: сколько запросов выполнилось, сколько времени они заняли, откуда вызваны. По этим данным находят лишние и медленные запросы.

Прикладной код обычно не создает трекер через `new`. Объект выдает соединение: метод [Connection::startTracker](../../db/connection/start-tracker.md) включает сбор и возвращает трекер. Метод [Connection::stopTracker](../../db/connection/stop-tracker.md) выключает сбор, а [Connection::getTracker](../../db/connection/get-tracker.md) возвращает текущий объект.

Объект одного запроса — [`SqlTrackerQuery`](../sql-tracker-query/index.md). Трекер создает его в методе [getNewTrackerQuery](get-new-tracker-query.md) и отдает через [getQueries](get-queries.md) и итератор.

Как искать лишние запросы по шагам — в статье [Отладка запросов](../../../../database/sql-tracker.md).

**Пример.** Код запускает трекер, выполняет два запроса и печатает их число и тексты:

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

echo $tracker->getCounter() . ' queries' . PHP_EOL;

foreach ($tracker as $query)
{
    echo $query->getSql() . PHP_EOL;
}
```

Код выведет число запросов и два текста. Например:

```text
2 queries
SELECT COUNT(*) FROM b_user
LIMIT 0, 1

SELECT MAX(ID) FROM b_user
LIMIT 0, 1
```

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает трекер и читает глубину стека из конфигурации ядра | |
| [reset](reset.md) | Обнуляет список запросов, время и счетчик | |
| [getNewTrackerQuery](get-new-tracker-query.md) | Создает объект запроса и добавляет его в список | |
| [addTime](add-time.md) | Прибавляет время запроса к общему времени | |
| [getCounter](get-counter.md) | Возвращает число запросов | |
| [getTime](get-time.md) | Возвращает общее время запросов | |
| [getQueries](get-queries.md) | Возвращает список объектов запросов | |
| [getDepthBackTrace](get-depth-back-trace.md) | Возвращает глубину стека вызовов | |
| [setDepthBackTrace](set-depth-back-trace.md) | Задает глубину стека вызовов | |
| [startFileLog](start-file-log.md) | Задает файл для записи запросов | |
| [writeFileLog](write-file-log.md) | Дописывает запрос, время и стек вызовов в файл | |
| [stopFileLog](stop-file-log.md) | Выключает запись в файл | |
| [rewind](rewind.md) | Переводит итератор на первый запрос | |
| [current](current.md) | Возвращает текущий запрос | |
| [key](key.md) | Возвращает ключ текущего запроса | |
| [next](next.md) | Переводит итератор на следующий запрос | |
| [valid](valid.md) | Проверяет, есть ли текущий запрос | |

Класс реализует интерфейс `\Iterator`, поэтому трекер обходят в `foreach`. Пять методов итератора вызываются при обходе сами.

## Смотрите также

- [Connection::startTracker](../../db/connection/start-tracker.md)
- [Connection::stopTracker](../../db/connection/stop-tracker.md)
- [Connection::getTracker](../../db/connection/get-tracker.md)
- [Result::getTrackerQuery](../../db/result/get-tracker-query.md)
- [Отладка запросов](../../../../database/sql-tracker.md)
