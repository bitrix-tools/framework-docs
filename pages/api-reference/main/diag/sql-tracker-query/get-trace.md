---
title: Получить стек вызовов SqlTrackerQuery::getTrace
description: Метод SqlTrackerQuery::getTrace возвращает стек вызовов, из которого код выполнил запрос, или null, если стек еще не сохранили.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getTrace` возвращает стек вызовов запроса. По стеку видно, какой код выполнил запрос. Тот же стек можно прочитать по ключу `TRACE` при доступе к объекту как к массиву.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getTrace()
```

## Возвращаемое значение

Метод возвращает массив `array`. Если стек еще не сохранили методом [finishQuery](finish-query.md) или [setTrace](set-trace.md), метод возвращает `null`.

Каждый элемент массива содержит ключи:

| Ключ | Значение |
| --- | --- |
| `file` | Путь к файлу, из которого выполнен вызов |
| `line` | Номер строки вызова |
| `class` | Имя класса вызванного метода или `null` для функции |
| `type` | `->` для метода объекта, `::` для статического метода или `null` для функции |
| `function` | Имя вызванной функции или метода |
| `args` | Аргументы вызова. Для стека из [finishQuery](finish-query.md) — пустой массив |

Первый элемент стека запроса D7 — вызов [Connection::query](../../db/connection/query.md). Подробнее о глубине стека и обработке аргументов — в разделе [Стек вызовов](index.md#trace).

## Примеры

**Пример.** Код выполняет запрос методом `queryScalar` и выводит функции из стека вызовов. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$tracker = $connection->startTracker(true);

try
{
    $connection->queryScalar('SELECT 1');
}
finally
{
    $connection->stopTracker();
}

foreach ($tracker->getQueries()[0]->getTrace() as $frame)
{
    echo $frame['class'] . $frame['type'] . $frame['function'] . PHP_EOL;
}
```

Код выведет:

```text
Bitrix\Main\DB\Connection->query
Bitrix\Main\DB\Connection->queryScalar
```

Метод `queryScalar` вызывает метод `query`, поэтому в стеке два элемента. Первый элемент — вызов `query` в файле класса `Connection`, второй — вызов `queryScalar` в файле примера. Путь к файлу и номер строки каждого вызова — в ключах `file` и `line`.

## Смотрите также

- [SqlTrackerQuery::setTrace](set-trace.md)
- [SqlTrackerQuery::finishQuery](finish-query.md)
