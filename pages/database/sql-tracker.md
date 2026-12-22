---
title: Отладка запросов
description: 'Как собрать SQL-запросы участка кода через SqlTracker: запуск и остановка трекинга, текст, время, стек вызовов и binds запросов, запись лога в файл, лог всех запросов через $DBDebugToFile.'
---

Класс `Bitrix\Main\Diag\SqlTracker` собирает сведения о SQL-запросах, которые выполняет соединение с базой данных. Трекер помогает найти лишние и медленные запросы в участке кода. Для каждого запроса он хранит текст, время выполнения, стек вызовов и параметр `binds`.

Чтобы собрать запросы участка кода, запустите трекер через объект соединения `Bitrix\Main\DB\Connection`. Метод `Bitrix\Main\Application::getConnection()` возвращает объект соединения. Чтобы посмотреть число запросов на странице без изменения кода, используйте [статистику SQL-запросов в панели отладки](../advanced/debug.md#sql-stat).

## Запустить и остановить трекинг {#start-stop}

Трекером управляют три метода объекта `Connection`:

-  [`startTracker($reset = false)`](../api-reference/main/db/connection/start-tracker.md) — включает сбор сведений о запросах и возвращает объект `SqlTracker`. Если у соединения еще нет трекера, метод создает его. Повторный вызов возвращает тот же объект. Параметр `$reset` типа `bool` определяет, что делать со сведениями, которые трекер собрал раньше. `true` — очищает список запросов, счетчик и общее время, затем включает сбор. `false` — включает сбор и добавляет новые запросы к уже собранным.

-  [`stopTracker()`](../api-reference/main/db/connection/stop-tracker.md) — выключает сбор и ничего не возвращает. Объект трекера и собранные сведения остаются, их можно читать после остановки.

-  [`getTracker()`](../api-reference/main/db/connection/get-tracker.md) — возвращает объект `SqlTracker` соединения или `null`, если трекинг на соединении еще не запускали.

У соединения один трекер, и его использует не только проверяемый код. Вызов `startTracker(true)` очищает сведения, которые до него собрал любой код, а `stopTracker()` выключает сбор для всего соединения.

Проверяйте код трекером при выключенной статистике SQL-запросов в панели отладки. Если статистика включена, трекинг работает с начала обработки страницы, и метод `getTracker()` возвращает трекер с уже собранными запросами страницы, хотя проверяемый код его не запускал. Вызовы `startTracker(true)` и `stopTracker()` в проверяемом коде тогда исказят статистику панели.

В трекер попадают запросы через методы `Connection`, которые выполнены между `startTracker()` и `stopTracker()`, в том числе запросы, которые завершились исключением `Bitrix\Main\DB\SqlQueryException`. Как обработать исключение, описано в разделе [Как обработать ошибку запроса](query-execution.md#query-errors). Запросы классического API через `$DB->Query()` трекер не собирает, если статистика SQL-запросов в панели отладки выключена.

Оберните проверяемый код в `try ... finally`, чтобы трекинг остановился и при исключении.

**Пример.** Код отслеживает один запрос. Второй запрос код выполняет после `stopTracker()`, и в трекер он не попадает:

```php
use Bitrix\Main\Application;
use Bitrix\Main\UserTable;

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

$connection->queryScalar('SELECT MAX(ID) FROM ' . UserTable::getTableName());

echo $tracker->getCounter(); // 1
```

**Пример.** Вызов `startTracker()` без аргумента продолжает сбор в тот же объект. После предыдущего фрагмента счетчик становится равен 2. Для краткости во фрагменте нет `try ... finally`:

```php
$connection->startTracker();
$connection->queryScalar('SELECT MIN(ID) FROM ' . UserTable::getTableName());
$connection->stopTracker();

echo $tracker->getCounter(); // 2
```

На рабочем сайте включайте трекинг только вокруг проверяемого участка кода и останавливайте его методом `stopTracker()`. Пока трекинг включен, трекер хранит в памяти объект для каждого запроса вместе со стеком вызовов.

## Получить сведения о запросах {#queries}

Метод `getQueries()` объекта `SqlTracker` возвращает массив объектов [`Bitrix\Main\Diag\SqlTrackerQuery`](../api-reference/main/diag/sql-tracker-query/index.md) в порядке выполнения запросов. Методы объекта `SqlTrackerQuery`:

-  [`getSql()`](../api-reference/main/diag/sql-tracker-query/get-sql.md) — текст запроса `string` в том виде, в котором соединение отправило его в базу данных. Если запрос выполнен через `queryScalar()` или с параметром `$limit`, текст содержит добавленный `LIMIT`.

-  [`getTime()`](../api-reference/main/diag/sql-tracker-query/get-time.md) — время выполнения в секундах `float`. В него входит и время выборки строк через `fetch()` из результата запроса.

-  [`getQueryStartTime()`](../api-reference/main/diag/sql-tracker-query/get-query-start-time.md) — момент начала запроса, метка времени Unix в секундах `float` с долями секунды. По ней можно восстановить порядок запросов во времени и сопоставить их с другими событиями. Метод доступен с версии `main` 26.1200.0.

-  [`getTrace()`](../api-reference/main/diag/sql-tracker-query/get-trace.md) — стек вызовов `array`. Каждый элемент содержит ключи `file`, `line`, `class`, `type`, `function` и `args`. Глубина стека трекера ограничивает число элементов, ее задает метод [`setDepthBackTrace()`](#summary).

-  [`getNode()`](../api-reference/main/diag/sql-tracker-query/get-node.md) — идентификатор узла соединения `string`. Для подключения без кластера метод возвращает `'0'`.

-  [`getBinds()`](../api-reference/main/diag/sql-tracker-query/get-binds.md) — массив `$binds`, переданный в `query()`, `queryScalar()` или `queryExecute()`. Если массив не передан, `query()`, `queryExecute()` и запросы ORM дают пустой массив, а `queryScalar()` — `null`. Назначение параметра описано в разделе [Параметр binds](query-execution.md#binds) статьи о выполнении запросов.

**Пример.** Код отслеживает выборку пользователей через ORM и выводит сведения о каждом запросе:

```php
use Bitrix\Main\Application;
use Bitrix\Main\UserTable;

$connection = Application::getConnection();
$tracker = $connection->startTracker(true);

try
{
    $users = UserTable::getList([
        'select' => ['ID', 'LOGIN'],
        'filter' => ['=ACTIVE' => 'Y'],
        'limit' => 5,
    ])->fetchAll();
}
finally
{
    $connection->stopTracker();
}

foreach ($tracker->getQueries() as $query)
{
    print_r([
        'sql' => $query->getSql(),
        'time' => $query->getTime(),
        'node' => $query->getNode(),
        'binds' => $query->getBinds(),
        'trace' => $query->getTrace(),
    ]);
}
```

**Пример.** Код выбирает три самых медленных запроса из собранных. Переменная `$tracker` — объект из предыдущего примера:

```php
$queries = $tracker->getQueries();
usort($queries, fn($a, $b) => $b->getTime() <=> $a->getTime());
$slowestQueries = array_slice($queries, 0, 3);
```

## Получить общую статистику и настроить стек {#summary}

Методы объекта `SqlTracker` возвращают итоги по собранным запросам и управляют глубиной стека вызовов:

-  `getCounter()` — число собранных запросов `int`.

-  `getTime()` — суммарное время запросов в секундах `float`.

-  `getDepthBackTrace()` — глубина стека вызовов `int`. По умолчанию — значение ключа `depth_back_trace` [секции `exception_handling`](../framework/settings.md#exception-handling) в `.settings.php`, а если ключ не задан — 10.

-  `setDepthBackTrace($depthBackTrace)` — задает глубину стека `int` для следующих запросов. Стек уже собранных запросов не меняется. Значение `0` снимает ограничение, и трекер сохраняет стек целиком.

**Пример.** Код выводит итоги трекинга и уменьшает глубину стека до трех уровней:

```php
echo $tracker->getCounter() . ' queries, ' . round($tracker->getTime(), 4) . ' s';

$tracker->setDepthBackTrace(3);
```

## Записать лог трекера в файл {#file-log}

Записью управляют два метода объекта `SqlTracker`:

-  `startFileLog($filePath)` — включает запись каждого запроса в файл по абсолютному пути `$filePath` типа `string`. Трекер добавляет записи в конец файла. Если каталога нет, трекер создает его.

-  `stopFileLog()` — выключает запись.

Оба метода ничего не возвращают. Трекер пишет в файл только запросы, выполненные между `startTracker()` и `stopTracker()`.

{% note warning "" %}

Указывайте для лога каталог вне `DOCUMENT_ROOT`, доступный PHP на запись. Не размещайте лог внутри корня сайта, например в `/upload`. Файл в корне сайта можно скачать по URL, а лог содержит тексты запросов с данными и идентификатор сессии пользователя. Лог растет при каждом запросе, удаляйте его после отладки.

{% endnote %}

**Пример.** Код записывает в лог запрос, выполненный между `startFileLog()` и `stopFileLog()`:

```php
use Bitrix\Main\Application;
use Bitrix\Main\UserTable;

$connection = Application::getConnection();
$tracker = $connection->startTracker(true);

$logPath = dirname($_SERVER['DOCUMENT_ROOT']) . '/logs/sql_queries.log';
$tracker->startFileLog($logPath);

try
{
    $connection->queryScalar('SELECT COUNT(*) FROM ' . UserTable::getTableName());
}
finally
{
    $tracker->stopFileLog();
    $connection->stopTracker();
}
```

Каждая запись лога состоит из четырех частей:

-  строка со временем запроса в секундах и идентификатором сессии,
-  текст запроса,
-  стек вызовов,
-  строка-разделитель.

Если сессия не запущена, вместо идентификатора сессии в записи стоит `-`.

**Пример.** Запись, которую предыдущий фрагмент добавляет в лог:

```text
TIME: 0.000108 SESSION: abcdef0123456789abcdef0123456789

SELECT COUNT(*) FROM b_user
LIMIT 0, 1


 from Bitrix\Main\DB\Connection->query() /opt/www/bitrix/modules/main/lib/db/connection.php:357
 from Bitrix\Main\DB\Connection->queryScalar() /opt/www/local/debug.php:15
----------------------------------------------------------
```

### Записать все запросы сайта через $DBDebugToFile {#dbdebugtofile}

Переменная `$DBDebugToFile` в файле `/bitrix/php_interface/dbconn.php` включает лог всех запросов сайта без изменения кода. Если файл `dbconn.php` есть в `/local/php_interface/`, ядро подключает его вместо файла из `/bitrix/`.

Задавайте переменную в `dbconn.php`. После установки файл уже содержит строку `$DBDebugToFile = false;`, и она перезаписывает значение, заданное в скрипте до подключения `prolog_before.php`.

**Пример.** Строка в `dbconn.php`, которая включает лог:

```php
$DBDebugToFile = true;
```

Когда переменная равна `true`, ядро на каждом хите:

-  запускает трекинг на соединении с начала обработки страницы,
-  пишет лог в файл `$_SERVER['DOCUMENT_ROOT'] . '/mysql_debug.sql'` — другой путь задать нельзя,
-  добавляет в лог запросы через методы `Connection`, ORM и классический API `$DB->Query()`, в том числе запросы ядра.

Формат записи тот же, что у [лога трекера](#file-log). В строке заголовка запроса через `$DB->Query()` после идентификатора сессии стоит `CONN:` и номер соединения с базой данных.

Вызов `stopTracker()` в проверяемом коде прекращает запись в лог запросов через `Connection`. Вызов `stopFileLog()` прекращает запись всех запросов в `mysql_debug.sql`, а `startFileLog()` переключает лог в другой файл. Не вызывайте эти методы, пока включен `$DBDebugToFile`.

{% note warning "" %}

Файл `mysql_debug.sql` лежит в корне сайта, и веб-сервер может отдать его по адресу `/mysql_debug.sql`. Лог содержит тексты запросов с данными и идентификаторы сессий пользователей и растет на каждом хите. Включайте `$DBDebugToFile` только на время отладки, затем верните `false` и удалите файл. Чтобы записать запросы участка кода в файл вне `DOCUMENT_ROOT`, используйте `startFileLog()`.

{% endnote %}

## Связанные материалы

-  [Отладка](../advanced/debug.md)
-  [Выполнение запросов](query-execution.md)
-  [Connection::startTracker](../api-reference/main/db/connection/start-tracker.md)
-  [Connection::stopTracker](../api-reference/main/db/connection/stop-tracker.md)
-  [Connection::getTracker](../api-reference/main/db/connection/get-tracker.md)
-  [Connection::setTracker](../api-reference/main/db/connection/set-tracker.md) — задать соединению свой объект трекера
-  [HandlerSocket](handlersocket.md) — как трекером проверить, что выборка ушла в HandlerSocket
