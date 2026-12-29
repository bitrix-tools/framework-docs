---
title: Конфигурация
description: 'Конфигурация подключения к базе данных в Bitrix Framework: секция connections в .settings.php, классы соединений, режимы подключения, дополнительное соединение для ORM, Memcache, Memcached и Redis.'
---

Конфигурация подключения к базе данных в Bitrix Framework хранится в файле `/bitrix/.settings.php` в секции `connections`.

Файл `/bitrix/php_interface/dbconn.php` относится к классическому ядру. Ядро продолжает подключать его при загрузке для совместимости, например для констант и параметров отладки `$DBDebug` и `$DBDebugToFile`. Параметры подключения для [`Application::getConnection()`](../api-reference/main/application/get-connection.md) и ORM задавайте в секции `connections` файла `.settings.php`.

Настройки подключения в `dbconn.php` не заменяют секцию `connections`. Сохраняйте сам файл для совместимости. Подробнее о назначении обоих файлов и размещении конфигурации в `/local/` читайте в статье [Конфигурация ядра](../framework/settings.md).

Задайте параметры основного соединения `default` в секции `connections`:

```php
'connections' => [
    'value' => [
        // Основное соединение с базой данных
        'default' => [
            'className' => \Bitrix\Main\DB\MysqliConnection::class, // Используем драйвер MySQLi для соединения
            'host' => 'localhost', // Хост базы данных
            'database' => 'bx', // Имя базы данных
            'login' => 'db_user', // Имя пользователя БД
            'password' => '***', // Пароль пользователя
            'charset' => 'utf8mb4', // Кодировка соединения
            'options' => 2, // Дополнительные опции соединения (2 — отложенное соединение)
        ],
    ],
    'readonly' => true, // Запрещает изменение настроек во время выполнения скрипта
],
```

Ключ `charset` задает кодировку соединения. Его значение должно совпадать с кодировкой базы, подробнее — в статье [Кодировка](../advanced/encoding.md). Пример соединения с PostgreSQL приведен в статье [Миграция на PostgreSQL](./postgresql/migration.md#wizard-migration).

{% note warning "" %}

Установите параметр  `readonly => true` для секции `connections`, чтобы предотвратить изменение настроек подключения во время работы.

{% endnote %}

## Классы для работы с базой данных

Параметр `className` определяет класс для работы с базой данных.

Основные СУБД:

-  MySQL — [`\Bitrix\Main\DB\MysqliConnection`](../api-reference/main/db/mysqli-connection/index.md), требует расширение `mysqli`,

-  PostgreSQL — [`\Bitrix\Main\DB\PgsqlConnection`](../api-reference/main/db/pgsql-connection/index.md), требует расширение `pgsql` .

Дополнительные СУБД:

-  MS SQL — `\Bitrix\Main\DB\MssqlConnection`, требует расширение `sqlsrv`,

-  Oracle — `\Bitrix\Main\DB\OracleConnection`, требует расширение `oci8`.

Key-value хранилища:

-  Memcache — `\Bitrix\Main\Data\MemcacheConnection`, требует расширение `memcache`,

-  Memcached —  `\Bitrix\Main\Data\MemcachedConnection`, требует расширение `memcached`,

-  Redis — `\Bitrix\Main\Data\RedisConnection`, требует расширение `redis`,

-  HandlerSocket — `\Bitrix\Main\Data\HsphpReadConnection`, требует библиотеку `HSPHP`.

## Режимы подключения

Параметр `options` управляет режимом подключения к базе данных. Принимает числовые флаги:

-  `1` (`Connection::PERSISTENT`) — постоянное соединение, не закрывается после завершения скрипта,

-  `2` (`Connection::DEFERRED`) — отложенное соединение, устанавливается только при первом запросе.

Флаги можно объединять через битовые операции:

-  `3` = `1 | 2` — `PERSISTENT` + `DEFERRED`,

-  `0` — обычное соединение, без специальных режимов.

## Добавить дополнительное соединение

Чтобы добавить дополнительное соединение с базой данных, дополните секцию `connections` в файле конфигурации `/bitrix/.settings.php`.

```php
'connections' => [
    'value' => [
        // Основное соединение с базой данных
        'default' => [
            'className' => \Bitrix\Main\DB\MysqliConnection::class,
            'host' => 'localhost',
            'database' => 'bx',
            'login' => 'db_user',
            'password' => '***',
            'options' => 2,
        ],

        // Дополнительное соединение с Redis для кеширования
        'redis' => [
            'className' => \Bitrix\Main\Data\RedisConnection::class, // Используем расширение Redis
            'host' => 'redis', // Хост Redis сервера
            'port' => 6379, // Порт для подключения к Redis
            'persistent' => true, // Постоянное соединение
        ],
    ],
    'readonly' => true,
],
```

Чтобы получить конкретное подключение в коде, укажите его название в методе [`Application::getConnection`](../api-reference/main/application/get-connection.md).

```php
// Получить подключение по умолчанию default
$db = \Bitrix\Main\Application::getConnection();

// Получить конкретное подключение
$db = \Bitrix\Main\Application::getConnection('default');
$redis = \Bitrix\Main\Application::getConnection('redis');
```

## Использовать дополнительное соединение в ORM

Метод [`DataManager::getConnectionName()`](../api-reference/main/orm/data/data-manager/get-connection-name.md) возвращает имя соединения для ORM-класса. По умолчанию он возвращает `default`. Чтобы работать с другой базой данных, добавьте SQL-соединение в секцию `connections` файла `.settings.php` и переопределите метод в своем ORM-классе.

Добавьте соединение `reporting` в массив `connections['value']` рядом с `default`:

```php
'reporting' => [
    'className' => \Bitrix\Main\DB\MysqliConnection::class,
    'host' => 'localhost',
    'database' => 'reports',
    'login' => 'reports_user',
    'password' => '***',
    'options' => 2,
],
```

Внутри своего класса, который наследует [`Bitrix\Main\ORM\Data\DataManager`](../api-reference/main/orm/data/data-manager/index.md), добавьте метод:

```php
public static function getConnectionName()
{
    return 'reporting';
}
```

Имя `reporting` должно совпадать с ключом соединения в конфигурации. ORM будет выполнять запросы этого класса через соединение `reporting`. Подготовьте в выбранной базе таблицу и поля, которые описывают методы `getTableName()` и `getMap()` вашего класса. Вызов `Application::getConnection('reporting')` сам по себе не меняет соединение ORM-класса.

## Подключить key-value хранилище {#key-value}

### Memcache

Класс подключения — `\Bitrix\Main\Data\MemcacheConnection`.

```php
'memcache' => [
    'className' => \Bitrix\Main\Data\MemcacheConnection::class,
    'host' => '127.0.0.1',
    'port' => 11211,
    'persistent' => true,
    'connectionTimeout' => 1,
],
```

-  `host` — хост сервера. По умолчанию имеет значение `localhost`.

-  `port` — порт сервера. По умолчанию имеет значение `11211`.

-  `connectionTimeout` — таймаут подключения в секундах. По умолчанию `1`.

-  `persistent` — использовать постоянное соединение. По умолчанию `true`.

Чтобы подключить кластер, вместо `host` и `port` укажите параметр `servers` — массив серверов. Каждый элемент может содержать параметры `host`, `port`  и `weight`. По умолчанию  `weight` имеет значение `1`.

```php
'memcache.cluster' => [
    'className' => \Bitrix\Main\Data\MemcacheConnection::class,
    'servers' => [
        ['host' => '10.0.0.10', 'port' => 11211, 'weight' => 2],
        ['host' => '10.0.0.11', 'port' => 11211, 'weight' => 1],
    ],
    'persistent' => true,
    'connectionTimeout' => 1,
],
```

### Memcached

Класс подключения — `\Bitrix\Main\Data\MemcachedConnection`.

-  `host` — хост сервера. По умолчанию имеет значение `localhost`.

-  `port` — порт сервера. По умолчанию имеет значение `11211`.

-  `persistent` — использовать постоянное соединение. По умолчанию `true`.

-  `connectionTimeout` — таймаут подключения в миллисекундах. По умолчанию `1000`.

-  `serializer` — сериализатор `Memcached::OPT_SERIALIZER`. Например, `\Memcached::SERIALIZER_PHP`.

```php
'memcached' => [
    'className' => \Bitrix\Main\Data\MemcachedConnection::class,
    'host' => '127.0.0.1',
    'port' => 11211,
    'persistent' => true,
    'connectionTimeout' => 1000,
    'serializer' => \Memcached::SERIALIZER_PHP,
],
```

Чтобы подключить кластер, вместо `host` и `port` укажите параметр `servers` — массив серверов. Каждый элемент может содержать параметры `host`, `port`  и `weight`. По умолчанию  `weight` имеет значение `1`.

```php
'memcached.cluster' => [
    'className' => \Bitrix\Main\Data\MemcachedConnection::class,
    'servers' => [
        ['host' => '10.0.0.20', 'port' => 11211, 'weight' => 1],
        ['host' => '10.0.0.21', 'port' => 11211, 'weight' => 1],
    ],
    'persistent' => true,
    'connectionTimeout' => 1000,
    'serializer' => \Memcached::SERIALIZER_PHP,
],
```

### Redis

Класс подключения — `\Bitrix\Main\Data\RedisConnection`.

Задайте параметры именованного соединения в секции `connections`. Для хранения сессий используйте секцию `session`, как в статье [Сессии](../framework/sessions.md). Таймаут чтения в обеих секциях задавайте ключом `readTimeout`, а не `read_timeout`.

-  `host` — хост сервера. Для одного сервера задайте `host` и `port` вместе: если нет хотя бы одного из них, подключение завершится исключением. В элементах массива `servers` значение по умолчанию — `localhost`.

-  `port` — порт сервера. В элементах массива `servers` значение по умолчанию — `6379`.

-  `password` — пароль для аутентификации. Доступен с версии main 25.800.0. Работает только для одного сервера, при подключении к кластеру пароль не передается.

-  `persistent` — использовать постоянное соединение. Для одного сервера задавайте ключ всегда: без него PHP выводит предупреждение `Undefined array key "persistent"`. Для кластера по умолчанию `true`.

-  `timeout` — таймаут подключения в секундах. По умолчанию для одного сервера `0` — действует настройка PHP `default_socket_timeout`.

-  `readTimeout` — таймаут чтения в секундах. По умолчанию для одного сервера `0` — действует настройка PHP `default_socket_timeout`.

-  `serializer` — сериализатор, опция `Redis::OPT_SERIALIZER`. Значение задается константой класса `Redis`. По умолчанию `SERIALIZER_PHP` или `SERIALIZER_IGBINARY`, если доступен.

-  `compression` — тип компрессии, опция `Redis::OPT_COMPRESSION`. Значение задается константой класса `Redis`, например, `COMPRESSION_LZ4`, `COMPRESSION_ZSTD`. По умолчанию `COMPRESSION_LZ4`, если расширение `redis` собрано с поддержкой LZ4. Иначе компрессия не включается.

-  `compression_level` — уровень компрессии, опция `Redis::OPT_COMPRESSION_LEVEL`. Целое число, по умолчанию `0` — алгоритм работает в стандартном режиме.

-  `failover` — политика failover для кластера, опция `RedisCluster::OPT_SLAVE_FAILOVER`. Применяется, если указано несколько серверов. Значение задается константой класса `RedisCluster`: `FAILOVER_NONE`, `FAILOVER_ERROR`, `FAILOVER_DISTRIBUTE` или `FAILOVER_DISTRIBUTE_SLAVES`. По умолчанию `FAILOVER_NONE`.

```php
'redis' => [
    'className' => \Bitrix\Main\Data\RedisConnection::class,
    'host' => '127.0.0.1',
    'port' => 6379,
    'password' => 'secret',
    'persistent' => true,
    'timeout' => 1.5,
    'readTimeout' => 1.0,
    'serializer' => \Redis::SERIALIZER_PHP,
    'compression' => \Redis::COMPRESSION_NONE,
],
```

Константы `SERIALIZER_IGBINARY` и `COMPRESSION_LZ4` определены не на каждой установке: они появляются, только если расширение `redis` собрано с поддержкой igbinary и LZ4. Если задать их на сервере без такой сборки, PHP остановится с ошибкой при чтении `.settings.php`, и сайт перестанет открываться. Проще не задавать `serializer` и `compression`, тогда ядро выберет доступный вариант. Если ключи нужны, указывайте их после проверки:

```php
'serializer' => defined('Redis::SERIALIZER_IGBINARY') ? \Redis::SERIALIZER_IGBINARY : \Redis::SERIALIZER_PHP,
'compression' => defined('Redis::COMPRESSION_LZ4') ? \Redis::COMPRESSION_LZ4 : \Redis::COMPRESSION_NONE,
```

{% note info "" %}

Про варианты значений для параметров `serializer`, `persistent`, `failover`, `timeout`, `readTimeout` можно прочитать в официальной документации расширения `redis`.

{% endnote %}

Чтобы подключить кластер, вместо `host` и `port` укажите параметр `servers` — массив серверов. Каждый элемент может содержать параметры `host` и `port`.

```php
'redis.cluster' => [
    'className' => \Bitrix\Main\Data\RedisConnection::class,
    'servers' => [
        ['host' => '10.0.0.30', 'port' => 6379],
        ['host' => '10.0.0.31', 'port' => 6379],
        ['host' => '10.0.0.32', 'port' => 6379],
    ],
    'failover' => \RedisCluster::FAILOVER_DISTRIBUTE,
    'persistent' => true,
    'timeout' => 1.5,
    'readTimeout' => 1.0,
],
```

### HandlerSocket

HandlerSocket — это плагин для MySQL, который работает без SQL-запросов. Он снижает нагрузку на сервер и ускоряет обработку данных.

Добавьте указание на HandlerSocket в основное соединение:

```php
'default' => [
    'className' => \Bitrix\Main\DB\MysqliConnection::class,
    'handlersocket' => [
        'read' => 'handlersocket', // Использовать HandlerSocket для чтения
    ],
],
```

Добавьте отдельное соединение для HandlerSocket с указанием хоста и порта. Порт передайте строкой: при числе класс `HsphpReadConnection` выбрасывает `ConfigurationException`.

```php
'handlersocket' => [
    'className' => \Bitrix\Main\Data\HsphpReadConnection::class,
    'host' => 'localhost',  // Хост сервера HandlerSocket
    'port' => '9998',       // Порт для чтения, строкой
],
```

Какие выборки идут через HandlerSocket, какая библиотека нужна на стороне PHP и как проверить работу, читайте в статье [HandlerSocket](./handlersocket.md).
