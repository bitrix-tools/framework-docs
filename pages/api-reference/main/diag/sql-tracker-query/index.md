---
title: SqlTrackerQuery — сведения об отслеженном SQL-запросе
description: 'Класс Bitrix\Main\Diag\SqlTrackerQuery хранит сведения об одном SQL-запросе, который собрал трассировщик SqlTracker — текст, binds, время, число строк, стек вызовов и узел соединения.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `SqlTrackerQuery` хранит сведения об одном SQL-запросе: текст, параметр `binds`, время выполнения, число выбранных и прочитанных строк, стек вызовов и идентификатор узла соединения. Трассировщик [`Bitrix\Main\Diag\SqlTracker`](../sql-tracker/index.md) создает объекты класса, по одному на каждый запрос, пока отслеживание включено.

Чтобы получить объекты, включите отслеживание методом [Connection::startTracker](../../db/connection/start-tracker.md), выполните проверяемый код и остановите отслеживание методом [Connection::stopTracker](../../db/connection/stop-tracker.md). Метод `SqlTracker::getQueries` возвращает массив объектов `SqlTrackerQuery` в порядке выполнения запросов. Трассировщик реализует интерфейс `\Iterator`, поэтому объекты можно перебрать и в цикле `foreach ($tracker as $query)`. Метод [Result::getTrackerQuery](../../db/result/get-tracker-query.md) возвращает сведения о запросе одного результата.

Методы чтения нужны, чтобы найти лишние и медленные запросы. Ядро само вызывает методы записи и этапов запроса. Вызывайте их из своего кода, только если собираете в трассировщик свои сведения, например запросы, которые выполняет код в обход объекта соединения. Объект для такого запроса создайте методом `SqlTracker::getNewTrackerQuery`, а не конструктором.

Ядро заполняет объекты не только для запросов D7. Если в панели отладки включена статистика SQL-запросов, классический API тоже записывает в трассировщик запросы `$DB->Query`. Модуль Монитор производительности (`perfmon`) читает из объектов число строк, число колонок и размер выборки. Подробнее об отслеживании — в статье [Отладка запросов](../../../../database/sql-tracker.md).

**Пример.** Код отслеживает два запроса, читает строки первого результата и выводит сведения о каждом запросе. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$tracker = $connection->startTracker(true);

try
{
    $connection->query('SELECT 1 AS ID UNION SELECT 2')->fetchAll();
    $connection->query('SELECT 3 AS ID');
}
finally
{
    $connection->stopTracker();
}

foreach ($tracker as $index => $query)
{
    printf("%d: %s\n", $index, $query->getSql());
    printf("  rows: %d, fetched: %d, bytes: %d\n", $query->getSelectedRowsCount(), $query->getFetchedRowsCount(), $query->getLength());
    printf("  node: %s, trace: %d, time: %.4f s\n", $query->getNode(), count($query->getTrace()), $query->getTime());
}
```

Код выведет:

```text
0: SELECT 1 AS ID UNION SELECT 2
  rows: 2, fetched: 2, bytes: 2
  node: 0, trace: 1, time: 0.0004 s
1: SELECT 3 AS ID
  rows: 1, fetched: 0, bytes: 0
  node: 0, trace: 1, time: 0.0002 s
```

Код не читал строки второго запроса, поэтому число прочитанных строк и их размер равны нулю. Время меняется от запуска к запуску. В стеке один элемент — вызов `query` из скрипта примера. Если запрос выполняет компонент или модуль, элементов больше.

## Методы класса {#methods}

### Этапы запроса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект запроса для трассировщика | |
| [startQuery](start-query.md) | Запоминает текст запроса и начинает замер времени | |
| [finishQuery](finish-query.md) | Завершает замер времени и сохраняет стек вызовов | |
| [restartQuery](restart-query.md) | Начинает дополнительный замер времени | |
| [refinishQuery](refinish-query.md) | Завершает дополнительный замер и прибавляет его к времени запроса | |

### Сведения о выборке

| Метод | Описание | С версии |
| --- | --- | --- |
| [addLength](add-length.md) | Прибавляет размер прочитанной строки | |
| [getLength](get-length.md) | Возвращает размер прочитанных строк в байтах | |
| [incrementFetched](increment-fetched.md) | Увеличивает на единицу число прочитанных строк | |
| [getFetchedRowsCount](get-fetched-rows-count.md) | Возвращает число прочитанных строк | |
| [setSelectedRowsCount](set-selected-rows-count.md) | Задает число выбранных строк | |
| [getSelectedRowsCount](get-selected-rows-count.md) | Возвращает число выбранных строк | |
| [setSelectedFieldsCount](set-selected-fields-count.md) | Задает число колонок результата | |
| [getSelectedFieldsCount](get-selected-fields-count.md) | Возвращает число колонок результата | |
| [setHasBigFields](set-has-big-fields.md) | Задает, есть ли в результате колонки больших типов | |
| [hasBigFields](has-big-fields.md) | Проверяет, есть ли в результате колонки больших типов | |

### Текст, параметры и окружение запроса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getSql](get-sql.md) | Возвращает текст запроса | |
| [setSql](set-sql.md) | Задает текст запроса | |
| [getBinds](get-binds.md) | Возвращает параметр `binds` запроса | |
| [setBinds](set-binds.md) | Задает параметр `binds` запроса | |
| [getState](get-state.md) | Возвращает этап страницы, на котором выполнен запрос | |
| [setState](set-state.md) | Задает этап страницы | |
| [getNode](get-node.md) | Возвращает идентификатор узла соединения | |
| [setNode](set-node.md) | Задает идентификатор узла соединения | |

### Время и стек вызовов

| Метод | Описание | С версии |
| --- | --- | --- |
| [getTime](get-time.md) | Возвращает время запроса в секундах | |
| [setTime](set-time.md) | Задает время запроса | |
| [addTime](add-time.md) | Прибавляет время к времени запроса | |
| [getQueryStartTime](get-query-start-time.md) | Возвращает момент начала запроса | |
| [setQueryStartTime](set-query-start-time.md) | Задает момент начала запроса | |
| [getTrace](get-trace.md) | Возвращает стек вызовов запроса | |
| [setTrace](set-trace.md) | Задает стек вызовов запроса | |

Момент начала запроса — метка времени Unix в секундах с долями секунды. Метод [startQuery](start-query.md) запоминает этот момент, а метод [restartQuery](restart-query.md) его не меняет.

### Доступ как к массиву

| Метод | Описание | С версии |
| --- | --- | --- |
| [offsetExists](offset-exists.md) | Проверяет, поддерживает ли объект ключ массива | |
| [offsetGet](offset-get.md) | Возвращает сведение о запросе по ключу массива | |
| [offsetSet](offset-set.md) | Ничего не делает — объект не меняется через запись в ключ | |
| [offsetUnset](offset-unset.md) | Ничего не делает — объект не меняется через удаление ключа | |

## Как ядро заполняет объект {#lifecycle}

Пока отслеживание включено, объект запроса D7 проходит четыре этапа:

| Этап | Кто вызывает | Что меняется в объекте |
| --- | --- | --- |
| Создание | Метод [Connection::query](../../db/connection/query.md) вызывает `SqlTracker::getNewTrackerQuery` | Трассировщик создает объект и добавляет его в список запросов. Метод `query` записывает идентификатор узла методом [setNode](set-node.md) |
| Выполнение | Реализация соединения, например `MysqliConnection`, вызывает [startQuery](start-query.md) перед отправкой запроса в базу данных и [finishQuery](finish-query.md) сразу после ответа | Объект сохраняет текст запроса, параметр `binds`, время выполнения и стек вызовов |
| Создание результата | Конструктор [Result](../../db/result/index.md) | Объект сохраняет число выбранных строк, число колонок и признак колонок больших типов |
| Чтение строк | Метод [Result::fetchRaw](../../db/result/fetch-raw.md), через него — `fetch` и `fetchAll` | Перед чтением строки метод вызывает [restartQuery](restart-query.md). Если строка есть, метод вызывает [incrementFetched](increment-fetched.md) и [addLength](add-length.md). Затем метод вызывает [refinishQuery](refinish-query.md), который прибавляет время чтения к времени запроса |

Ядро вызывает метод `finishQuery` до проверки ответа базы данных. Поэтому запрос с ошибкой тоже остается в трассировщике — с текстом, временем и стеком вызовов. У такого запроса нет результата, поэтому число строк и число колонок остаются равными нулю.

Метод [getTime](get-time.md) возвращает время выполнения вместе со временем чтения строк. Объект сразу прибавляет каждое изменение времени запроса и к общему времени трассировщика. Это общее время возвращает метод `SqlTracker::getTime`.

Классический API заполняет объект иначе. Если в панели отладки включена статистика SQL-запросов, метод `CDatabase::Query` создает объект через `SqlTracker::getNewTrackerQuery` и задает сведения методами записи: [setSql](set-sql.md), [setTime](set-time.md), [setTrace](set-trace.md), [setState](set-state.md), [setNode](set-node.md) и [setQueryStartTime](set-query-start-time.md). Чтобы учесть время чтения строк результата `CDBResult`, классический API вызывает метод [addTime](add-time.md). Методы этапов запроса и методы сведений о выборке классический API не вызывает. Поэтому у таких запросов число строк, число колонок и размер выборки равны нулю, а параметр `binds` — `null`.

## Стек вызовов {#trace}

Метод [finishQuery](finish-query.md) собирает стек функцией `debug_backtrace` через `Bitrix\Main\Diag\Helper::getBackTrace`:

- Глубину стека задает метод `SqlTracker::getDepthBackTrace`. По умолчанию глубина равна значению ключа `depth_back_trace` секции `exception_handling` в `.settings.php`. Если ключ не задан — 10 элементов. Обработчик ошибок [ExceptionHandler](../exception-handler/index.md) читает ту же секцию.
- Метод пропускает три первых элемента — вызов самого `getBackTrace`, вызов `finishQuery` и вызов `queryInternal` в реализации соединения. Первый элемент стека — вызов [Connection::query](../../db/connection/query.md) с файлом и строкой этого вызова. Код приложения вызывает метод `query` напрямую или через другой метод ядра, например [queryScalar](../../db/connection/query-scalar.md) или ORM. Во втором случае вызов из кода приложения — в следующих элементах стека.
- Метод не собирает аргументы функций. Ключ `args` у каждого элемента — пустой массив.

Объект одинаково обрабатывает стек, который собирает метод `finishQuery`, и стек, который передали в метод [setTrace](set-trace.md). Защищенный метод `filterTrace` убирает из элементов объекты и вложенные массивы, чтобы стек не держал их в памяти:

- В элементе остаются ключи `file`, `line`, `class`, `type`, `function` и `args`. Ключ, которого в исходном элементе нет, получает значение `null`. Остальные ключи, например `object`, в стек не попадают.
- Скалярный аргумент остается как есть. Вместо объекта в стеке остается имя его класса. Вместо `null` и ресурса — имя типа, например `NULL`.
- Метод обрабатывает только первый уровень аргумента-массива. Значения этого уровня он обрабатывает по тем же правилам, а вложенный массив заменяет строкой `array`.

## Доступ как к массиву {#array-access}

Класс реализует интерфейс `\ArrayAccess`. Так код, который читал сведения о запросах классического API как элементы массива, продолжает работать с объектами. Например, панель отладки читает этап страницы через `$query['BX_STATE']`.

| Ключ | Значение | Метод |
| --- | --- | --- |
| `BX_STATE` | Этап страницы | [getState](get-state.md) |
| `TIME` | Время запроса в секундах | [getTime](get-time.md) |
| `QUERY` | Текст запроса | [getSql](get-sql.md) |
| `TRACE` | Стек вызовов | [getTrace](get-trace.md) |
| `NODE_ID` | Идентификатор узла соединения | [getNode](get-node.md) |

Для другого ключа метод [offsetGet](offset-get.md) возвращает `false`, а `isset` — `false`. Запись в ключ и `unset` ничего не меняют и не выдают ошибку. Параметр `binds`, число строк, размер выборки и момент начала запроса через ключи недоступны. В новом коде вызывайте методы объекта.

## Смотрите также

- [Connection::startTracker](../../db/connection/start-tracker.md)
- [Connection::getTracker](../../db/connection/get-tracker.md)
- [Connection::setTracker](../../db/connection/set-tracker.md)
- [Result::getTrackerQuery](../../db/result/get-tracker-query.md)
- [Debug](../debug/index.md)
- [Отладка запросов](../../../../database/sql-tracker.md)
