---
title: HandlerSocket
description: 'HandlerSocket в Bitrix Framework: чтение ORM-выборок по первичному ключу в обход SQL, условия запросов, установка плагина в MariaDB, библиотека HSPHP и подключение в .settings.php.'
---

HandlerSocket — это плагин MySQL и MariaDB, который открывает отдельные порты для чтения и записи данных по собственному протоколу, без SQL-запросов. Подключайте HandlerSocket, если основная нагрузка на базу — частое чтение отдельных записей по первичному ключу. В опубликованном замере HandlerSocket обработал в семь раз больше запросов в секунду, чем MySQL через SQL-клиент, — раздел [Производительность HandlerSocket](#performance). Другие NoSQL-хранилища, которые поддерживает Bitrix Framework, описаны в статье [NoSQL](./nosql.md).

Для работы HandlerSocket нужны:

- плагин HandlerSocket в MySQL или MariaDB — раздел [Как установить HandlerSocket](#install),
- библиотека HSPHP на стороне PHP — раздел [Установить библиотеку HSPHP](#install-hsphp),
- два изменения в секции `connections` файла `/bitrix/.settings.php` — раздел [Как подключить HandlerSocket](#connect).

Ограничения HandlerSocket в Bitrix Framework:

- только чтение — добавление, изменение и удаление записей ORM-классов идут через основное SQL-подключение,
- HandlerSocket ускоряет только выборки одной записи по первичному ключу,
- метод `fetch()` при выборке через HandlerSocket возвращает значения полей строками, без объектов `DateTime` и других типов полей, — раздел [Что возвращает выборка](#result).

## Какие выборки идут через HandlerSocket {#orm-queries}

Ядро направляет в HandlerSocket только выборки через методы получения данных ORM-классов [`DataManager`](../api-reference/main/orm/data/data-manager/index.md). Методы и способ задать в них первичный ключ — в разделе [Условия выборки](#conditions). Выборки идут через HandlerSocket, только если в подключении ORM-класса задан ключ `handlersocket`, — раздел [Как подключить HandlerSocket](#connect).

### Условия выборки {#conditions}

Ядро отправляет запрос в HandlerSocket, если он отвечает всем требованиям:

- в `select` есть хотя бы одно поле — как методы заполняют `select`, если поля не заданы, описано ниже,
- в `select` нет полей-выражений [`ExpressionField`](../api-reference/main/orm/fields/expression-field/index.md),
- в запросе нет связей с другими таблицами, группировки, сортировки и условий `HAVING`,
- первичный ключ ORM-класса состоит из одного поля,
- фильтр содержит только первичный ключ с одним скалярным значением и оператором `=`,
- если поле первичного ключа есть в `select`, оно указано без алиаса.

Ядро выполняет остальные выборки обычным SQL-запросом через основное подключение.

Если поля выборки не заданы:

- `getList()` без ключа `select` выбирает все скалярные поля, и выборка идет через HandlerSocket,
- `query()` без `setSelect()` с методами `fetch()` и `exec()` выполняет SQL-запрос,
- `query()` без `setSelect()` с методами `fetchObject()` и `fetchCollection()` выбирает все скалярные поля, и выборка идет через HandlerSocket.

Ключи `limit` и `offset` не мешают выборке через HandlerSocket, но не применяются. С `offset` больше нуля результат расходится с SQL. HandlerSocket вернет запись, а SQL-запрос — пустой результат. Не передавайте `offset` в выборку по первичному ключу.

Ключ `count_total` при выборке через HandlerSocket не работает. Метод `getCount()` результата выбрасывает `\Bitrix\Main\ObjectPropertyException`.

Как задать выборку по первичному ключу в разных методах:

- [`getList()`](../api-reference/main/orm/data/data-manager/get-list.md), [`getRow()`](../api-reference/main/orm/data/data-manager/get-row.md) — в `filter` укажите поле первичного ключа с [префиксом `=`](../orm/querying-data.md#operators), например `'=ID' => 1`, а не `'ID' => 1`,
- [`getById($id)`](../api-reference/main/orm/data/data-manager/get-by-id.md), [`getRowById($id)`](../api-reference/main/orm/data/data-manager/get-row-by-id.md) — передайте только значение первичного ключа и не передавайте в `getRowById()` второй аргумент с ключом `filter`, иначе выборка уйдет в SQL,
- [`getByPrimary()`](../api-reference/main/orm/data/data-manager/get-by-primary.md) — не передавайте ключ `filter`, иначе выборка уйдет в SQL,
- [`query()`](../api-reference/main/orm/data/data-manager/query.md) — задайте условие через `where('ID', 1)`. Если результат читаете методом `fetch()`, задайте поля через `setSelect()`.

**Пример.** Запрос через `getList()` подходит для HandlerSocket:

```php
use Bitrix\Main\UserTable;

$user = UserTable::getList([
    'select' => ['ID', 'LOGIN', 'EMAIL'],
    'filter' => ['=ID' => 1],
])->fetch();
// ['ID' => '1', 'LOGIN' => '...', 'EMAIL' => '...'], значения — строки
```

**Пример.** Тот же запрос через построитель `query()`:

```php
use Bitrix\Main\UserTable;

$user = UserTable::query()
    ->setSelect(['ID', 'LOGIN', 'EMAIL'])
    ->where('ID', 1)
    ->fetch()
;
// ['ID' => '1', 'LOGIN' => '...', 'EMAIL' => '...'], значения — строки
```

## Что возвращает выборка {#result}

Метод `fetch()` возвращает ассоциативный массив или `false`, если записи с таким первичным ключом нет. Методы `getRow()` и `getRowById()` в этом случае возвращают `null`.

Ключи массива — имена полей ORM-класса. Ядро не применяет алиасы из `select`. Для `'select' => ['ID', 'USER_LOGIN' => 'LOGIN']` ключом будет `LOGIN`, а не `USER_LOGIN`.

Значения полей приходят строками в том виде, в каком их хранит база. Ядро не преобразует их в типы полей, в отличие от SQL-выборки. Например, дата приходит строкой, а не объектом [`Bitrix\Main\Type\DateTime`](../api-reference/main/type/date-time/index.md).

Методы `fetchObject()` и `fetchCollection()` при выборке через HandlerSocket возвращают объект и коллекцию, а значения приводят к типам полей. Например, `ID` будет целым числом, а булево поле — `true` или `false`.

Если в выборке есть поле даты или времени, а формат даты в региональных настройках сайта не совпадает с форматом, в котором дату хранит база, методы `fetchObject()` и `fetchCollection()` выбрасывают `\Bitrix\Main\ObjectException` с текстом `Incorrect date/time: <значение>`.

Например, на сайте с форматом даты `DD.MM.YYYY HH:MI:SS` в региональных настройках вызов `UserTable::getById(1)->fetchObject()` выбрасывает исключение, потому что без `select` выборка включает поле `DATE_REGISTER`.

Если коду нужны объекты дат из `fetch()`, преобразуйте строку сами, например `new \Bitrix\Main\Type\DateTime($value, 'Y-m-d H:i:s')`.

Если форматы даты не совпадают, не включайте поля дат в `select`, иначе `fetchObject()` и `fetchCollection()` выбросят исключение.

## Производительность HandlerSocket {#performance}

Замер HandlerSocket опубликован в 2010 году в статье [Using MySQL as a NoSQL — A story for exceeding 750,000 qps on a commodity server](http://yoshinorimatsunobu.blogspot.com/2010/10/using-mysql-as-nosql-story-for.html). Скорость замеряли на MySQL 5.1, все данные помещались в буферный пул InnoDB.

| Способ доступа | Запросов в секунду |
| --- | --- |
| MySQL через SQL-клиент | 105 000 |
| memcached | 420 000 |
| MySQL через HandlerSocket | 750 000 |

Результаты могут меняться в зависимости от версии MySQL и аппаратных характеристик сервера. Перед подключением на рабочем сайте сравните время выборки с HandlerSocket и без него на своей нагрузке.

## Как установить HandlerSocket {#install}

Получить плагин HandlerSocket можно двумя способами:

- **Соберите плагин из исходников MySQL.** Этот способ подходит, если нужно добавить HandlerSocket к существующей MySQL. Для сборки нужны исходный код той же версии MySQL, что установлена на сервере, и исходный код плагина из репозитория [HandlerSocket-Plugin-for-MySQL](https://github.com/DeNA/HandlerSocket-Plugin-for-MySQL).

- **Используйте MariaDB.** MariaDB — форк MySQL, в поставку которого входит плагин HandlerSocket. Способ подходит для новых проектов, где можно выбрать СУБД с нуля.

### Включить плагин в MariaDB {#enable-mariadb}

Подробная инструкция по настройке — в официальной документации [HandlerSocket Plugin for MariaDB](https://mariadb.com/docs/server/reference/sql-structure/nosql/handlersocket/).

1. Установите плагин один раз от имени пользователя root:

   ```sql
   INSTALL PLUGIN handlersocket SONAME 'handlersocket.so';
   ```

2. Добавьте параметры HandlerSocket в секцию `[mysqld]` конфигурационного файла `my.cnf`.

   **Пример.** Секция задает адрес, порты и число потоков чтения HandlerSocket:

   ```ini
   [mysqld]
   handlersocket_address="127.0.0.1"
   handlersocket_port="9998"
   handlersocket_port_wr="9999"
   handlersocket_threads=16
   ```

   - `handlersocket_address` — IP-адрес, на котором HandlerSocket принимает запросы.
   - `handlersocket_port` — порт чтения. Этот порт передайте в ключе `port` подключения HandlerSocket, подробнее — в разделе [Как подключить HandlerSocket](#connect).
   - `handlersocket_port_wr` — порт записи. Bitrix Framework его не использует.
   - `handlersocket_threads` — число потоков для чтения, от 1 до 3000. Необязательный параметр, по умолчанию 16. MariaDB рекомендует удвоенное число ядер процессора.

3. Перезапустите сервер базы данных.

### Установить библиотеку HSPHP {#install-hsphp}

На стороне PHP нужна библиотека [HSPHP](https://github.com/tz-lom/HSPHP) — клиент HandlerSocket с классом `\HSPHP\ReadSocket`. В состав продукта она не входит.

1. Разместите `composer.json` по инструкции из статьи [Composer](../get-started/composer.md) и установите библиотеку в каталоге с ним:

   ```bash
   composer require tz-lom/hsphp
   ```

2. Если Composer еще не подключен к Bitrix Framework, укажите путь к `composer.json` в настройке `composer.config_path` файла `/bitrix/.settings.php`. Путь укажите абсолютный или относительно корня сайта. При загрузке ядро подключает автозагрузчик `vendor/autoload.php` из каталога, где лежит `composer.json`.

   **Пример.** Секция `composer` указывает на `composer.json` вне корня сайта:

   ```php
   'composer' => [
       'value' => [
           'config_path' => '/home/bitrix/composer.json',
       ],
   ],
   ```

{% note warning "" %}

Добавляйте `composer.config_path` только после установки зависимостей. Если файла `vendor/autoload.php` нет, загрузка ядра завершается фатальной ошибкой.

{% endnote %}

## Как подключить HandlerSocket {#connect}

Секция `connections` файла `/bitrix/.settings.php` задает соединения с базой данных. О формате секции и ключах основного подключения `host`, `database`, `login`, `password`, `options` и `readonly` читайте в статье [Конфигурация](./configuration.md).

1. Проверьте, что порт чтения доступен с сервера сайта, например командой `nc -z <хост> <порт>`. Код возврата `0` означает, что порт принимает подключения.

2. Добавьте отдельное подключение для HandlerSocket. Ключи подключения:

   - `className` — класс подключения, `\Bitrix\Main\Data\HsphpReadConnection`. Обязательный ключ.
   - `host` — хост сервера HandlerSocket, непустая строка. Необязательный ключ, по умолчанию `localhost`.
   - `port` — порт чтения, непустая строка. Необязательный ключ, по умолчанию `9998`.

   Ключ `database` в подключении HandlerSocket не нужен. Ядро берет имя базы данных из подключения, в котором задан ключ `handlersocket`.

   **Пример.** Подключение `handlersocket` для чтения через локальный сервер:

   ```php
   'handlersocket' => [
       'className' => \Bitrix\Main\Data\HsphpReadConnection::class,
       'host' => 'localhost', // Хост сервера HandlerSocket
       'port' => '9998',      // Порт чтения, строкой
   ],
   ```

3. Добавьте ключ `handlersocket` в подключение `default`. Ключ действует на все ORM-классы, которые работают с этим подключением. Вложенный ключ `read` — строка, имя подключения из шага 2, через которое ORM выполняет подходящие выборки.

   **Пример.** Основное подключение отправляет подходящие выборки в подключение `handlersocket`:

   ```php
   'default' => [
       'className' => \Bitrix\Main\DB\MysqliConnection::class,
       // host, database, login, password — без изменений
       'handlersocket' => [
           'read' => 'handlersocket', // Имя подключения HandlerSocket
       ],
   ],
   ```

   Если ORM-класс работает не с подключением `default`, задайте ключ `handlersocket` в его подключении. Имя подключения ORM-класса возвращает метод [`getConnectionName()`](../api-reference/main/orm/data/data-manager/get-connection-name.md).

**Пример.** Итоговая секция `connections` после шагов 2 и 3:

```php
'connections' => [
    'value' => [
        // Основное подключение к MySQL через MySQLi
        'default' => [
            'className' => \Bitrix\Main\DB\MysqliConnection::class,
            'host' => 'localhost',       // Хост базы данных
            'database' => 'sitedb',
            'login' => 'siteuser',
            'password' => 'password',
            'options' => 2,              // 2 — отложенное подключение
            'handlersocket' => [
                'read' => 'handlersocket', // Подключение для чтения через HandlerSocket
            ],
        ],
        // Подключение HandlerSocket для чтения
        'handlersocket' => [
            'className' => \Bitrix\Main\Data\HsphpReadConnection::class,
            'host' => 'localhost',
            'port' => '9998',            // Порт чтения, строкой
        ],
    ],
    'readonly' => true,                  // Запрет менять подключения во время выполнения
],
```

### Ошибки настройки {#errors}

При ошибках из первых четырех строк таблицы ядро выбрасывает исключение и не выполняет вместо HandlerSocket SQL-запрос. Если ключ `read` указывает на подключение другого класса, исключения нет и все выборки идут через SQL. Какие выборки затрагивает ошибка, показывает последний столбец таблицы.

| Ошибка настройки | Исключение | Текст ошибки | Какие выборки затронуты |
| --- | --- | --- | --- |
| Подключения с именем из ключа `read` нет в секции `connections` | `TypeError` | Текст заканчивается на `Argument #1 ($connection) must be of type Bitrix\Main\Data\Connection, null given` | Любые выборки ORM-класса |
| Ключ `host` или `port` задан не строкой или пустой строкой | `\Bitrix\Main\Config\ConfigurationException` | `Invalid host parameter` или `Invalid port parameter` | Любые выборки ORM-класса, даже неподходящие для HandlerSocket |
| Библиотека HSPHP не подключена | `Error` | `Class "HSPHP\ReadSocket" not found` | Только подходящие для HandlerSocket, остальные идут через SQL |
| Сервер HandlerSocket недоступен | `\HSPHP\IOException` | `Connection to <хост>:<порт> failed` | Только подходящие для HandlerSocket, остальные идут через SQL |
| Ключ `read` указывает на подключение другого класса, например `\Bitrix\Main\DB\MysqliConnection` | Нет | — | Все выборки идут через SQL, запросы выборок появляются в трекере SQL-запросов — раздел [Как проверить работу HandlerSocket](#check) |

## Как проверить работу HandlerSocket {#check}

Чтобы убедиться, что выборка ушла в HandlerSocket, выполните ее с включенным трекером SQL-запросов на подключении ORM-класса. Подходящие выборки — в разделе [Какие выборки идут через HandlerSocket](#orm-queries). Выборка через HandlerSocket не выполняет SQL-запрос, поэтому трекер ее не показывает. Если запрос появился в трекере, он не отвечает одному из требований и ушел в SQL. Подробнее о трекере читайте в статье [Отладка запросов](./sql-tracker.md).

**Пример.** Код запускает трекер на подключении `UserTable`, выполняет выборку по первичному ключу и выводит число SQL-запросов. Если выборка ушла в HandlerSocket, код выведет `0`:

```php
use Bitrix\Main\Application;
use Bitrix\Main\UserTable;

$connection = Application::getConnection(UserTable::getConnectionName());
$tracker = $connection->startTracker(true);

UserTable::getList([
    'select' => ['ID', 'LOGIN'],
    'filter' => ['=ID' => 1],
])->fetch();

$connection->stopTracker();

echo count($tracker->getQueries());
```

Если трекер показывает SQL-запрос для выборки, которая отвечает всем требованиям, проверьте класс подключения в ключе `read` — раздел [Ошибки настройки](#errors).
