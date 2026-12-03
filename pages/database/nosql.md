---
title: NoSQL
description: 'NoSQL в Bitrix Framework: подключение Redis и Memcached в .settings.php, кластер Redis для сессий, работа с соединением через Application::getConnection().'
---

Bitrix Framework работает с key-value хранилищами Redis и Memcached:

-  Redis — для кеширования и хранения сессий,

-  Memcached — для кеширования данных.

Хранилище кеша задают в секции `cache` файла `/bitrix/.settings.php`, как в статье [Кеширование](../performance/caching.md#cache-config). Хранилище сессий задают в секции `session`, как в статье [Сессии](../framework/sessions.md#storage-config). Чтобы работать с хранилищем из своего кода, опишите именованное соединение в секции `connections` и получите его методом `Application::getConnection()`.

Для хранения сессий в Memcache используют обработчик `memcache`. Он работает с расширением `memcache`, а не `memcached`.

Для быстрого чтения записей MySQL по первичному ключу без SQL-запросов ORM поддерживает протокол HandlerSocket. Подробнее читайте в статье [HandlerSocket](./handlersocket.md).

## Подключить Redis

1. Установите расширение Redis для PHP. Без расширения ядро выбрасывает исключение `\Bitrix\Main\NotSupportedException` с текстом `redis extension is not loaded.` при получении соединения.

2. Откройте файл `/bitrix/.settings.php`.

3. Добавьте новое подключение в секцию `connections`:

```php
'connections' => [
    'value' => [
        'default' => [
            'className' => \Bitrix\Main\DB\MysqliConnection::class,
            // ... настройки существующего подключения в БД
        ],
        'custom.redis' => [
            'className' => \Bitrix\Main\Data\RedisConnection::class,
            'port' => 6379,
            'host' => '127.0.0.1',
            'serializer' => \Redis::SERIALIZER_IGBINARY,
            'persistent' => false,
        ],
        'custom2.redis' => [
            'className' => \Bitrix\Main\Data\RedisConnection::class,
            'port' => 6379,
            'host' => '127.0.0.4',
            'serializer' => \Redis::SERIALIZER_IGBINARY,
            'persistent' => false,
        ],
    ],
    'readonly' => true,
]
```

Константа `\Redis::SERIALIZER_IGBINARY` определена, только если расширение `redis` собрано с поддержкой igbinary. Иначе не задавайте ключ `serializer`, и ядро выберет сериализатор PHP.

Для соединения с одним сервером задавайте ключ `persistent`. Без него PHP выводит предупреждение `Undefined array key "persistent"` при подключении.

Пароль сервера задает ключ `password`. При подключении к кластеру ядро пароль не передает.

Каждое соединение получают по его имени методом [`Application::getConnection()`](../api-reference/main/application/get-connection.md), например `Application::getConnection('custom2.redis')`. Если соединения с таким именем нет в секции `connections`, метод возвращает `null`. Все ключи соединения описаны в статье [Конфигурация](configuration.md#key-value).

### Режимы кластера Redis

Режим подключения зависит от числа серверов в ключе `servers`. Если серверов больше одного, ядро создает подключение `\RedisCluster`. Если сервер один, ядро создает обычное подключение `\Redis` к этому серверу.

Ключи `host` и `port` верхнего уровня ядро учитывает, только если ключ `servers` пуст или не задан и заданы оба ключа. Если в итоге список серверов пуст, первый вызов `get()`, `set()` или `getResource()` выбрасывает исключение `\Bitrix\Main\NotSupportedException` с текстом `Empty server list to redis connection.`

### Как настроить Redis Cluster в режиме Multi-Master

Настройте хранение сессий в секции `session` файла `/bitrix/.settings.php`. Подробнее о выборе обработчика читайте в статье [Сессии](../framework/sessions.md). Для именованного соединения в секции `connections` используйте настройки из статьи [Конфигурация](configuration.md#key-value).

1. Укажите все мастер-узлы в массиве `servers` обработчика `session['value']['handlers']['general']`.

2. Задайте общие параметры кластера рядом с `servers`:

```php
// bitrix/.settings.php
return [
    // ...
    'session' => [
        'value' => [
            'mode' => 'default',
            'handlers' => [
                'general' => [
                    'type' => 'redis',
                    'servers' => [
                        [
                            'port' => 6379,
                            'host' => '127.0.0.1',
                        ],
                        [
                            'port' => 6379,
                            'host' => '127.0.0.2',
                        ],
                        [
                            'port' => 6379,
                            'host' => '127.0.0.3',
                        ],
                    ],
                    'serializer' => \Redis::SERIALIZER_IGBINARY,
                    'persistent' => false,
                    'failover' => \RedisCluster::FAILOVER_DISTRIBUTE,
                    'timeout' => null,
                    'readTimeout' => null,
                ],
            ],
        ]
    ]
];
```

Ключ `mode` со значением `default` включает обычный режим сессии. Ключ `type` обработчика `general` выбирает хранилище, для Redis — `redis`. Другие значения обоих ключей описаны в статье [Сессии](../framework/sessions.md#storage-config).

Ключи обработчика в примере:

-  `serializer` — сериализатор расширения `redis`, константа `\Redis::SERIALIZER_*`. По умолчанию igbinary, если расширение собрано с его поддержкой, иначе сериализатор PHP. Константа `\Redis::SERIALIZER_IGBINARY` из примера определена, только если расширение собрано с поддержкой igbinary,

-  `persistent` — `bool`, использовать постоянное соединение. В секции `session` для одного сервера по умолчанию `false`, для кластера — `true`,

-  `failover` — режим чтения с реплик. Действует, только если в `servers` больше одного сервера. Значения:
   -  `\RedisCluster::FAILOVER_NONE` — запросы выполняются только на основных узлах, значение по умолчанию,
   -  `\RedisCluster::FAILOVER_ERROR` — чтение с реплики, если основной узел отказал,
   -  `\RedisCluster::FAILOVER_DISTRIBUTE` — чтение распределяется между основными узлами и репликами,
   -  `\RedisCluster::FAILOVER_DISTRIBUTE_SLAVES` — чтение распределяется случайным образом между репликами,

-  `timeout` — число, время ожидания подключения в секундах. Для одного сервера по умолчанию `0`,

-  `readTimeout` — число, время ожидания ответа сервера после подключения в секундах. Для одного сервера по умолчанию `0`.

Таймаут чтения в секциях `session` и `connections` задает ключ `readTimeout`. Ключ `read_timeout` обработчик сессий не читает.

### Как настроить Redis в режиме Master-Slave

Задайте обработчик хранения сессий в секции `session` файла `/bitrix/.settings.php`, как в статье [Сессии](../framework/sessions.md).

Укажите в ключе `servers` основной сервер, который обрабатывает запись. Если сервер в списке один, ядро создает обычное подключение `\Redis` к этому серверу:

```php
// bitrix/.settings.php
return [
    'session' => [
        'value' => [
            'mode' => 'default',
            'handlers' => [
                'general' => [
                    'type' => 'redis',
                    'servers' => [
                        [
                            'port' => 6379,
                            'host' => '127.0.0.1'
                        ],
                    ],
                ],
            ],
        ],
    ],
];
```

### Как получить и использовать соединение с Redis

С Redis работают двумя способами:

-  через методы `get()` и `set()` объекта `RedisConnection`,

-  через нативный объект `\Redis` или `\RedisCluster` из метода `getResource()`.

**Пример.** Соединение `custom.redis` записывает и читает ключ, затем выполняет команду `setnx` через нативный объект:

```php
/**
 * @var \Bitrix\Main\Data\RedisConnection $connection
 */
$connection = \Bitrix\Main\Application::getConnection('custom.redis');
$connection->set('foo', 'bar'); // true
$value = $connection->get('foo'); // 'bar'

/**
 * Можно получить объект подключения напрямую
 *
 * @var \Redis|\RedisCluster
 */
$resource = $connection->getResource();
$resource->setnx('foo', 'bar'); // false, ключ уже существует
```

Класс `RedisConnection` предоставляет методы `get()` и `set()` и подключается к серверу при первом вызове. Метод `set()` возвращает `true` после записи. Метод `get()` возвращает сохраненное значение, для отсутствующего ключа — `false`. Массивы сохраняются и читаются без ручной сериализации.

Для остальных команд Redis, например `setnx()`, получите нативный объект методом `getResource()`. Каждый вызов метода создает новое подключение к серверу, поэтому получите объект один раз и сохраните его в переменной.

Если сервер Redis недоступен, первый вызов `get()` или `set()` выбрасывает исключение `\RedisException`.

## Подключить Memcached

1. Установите расширение Memcached для PHP. Без расширения ядро выбрасывает исключение `\Bitrix\Main\NotSupportedException` с текстом `memcached extension is not loaded.` при получении соединения.

2. Откройте файл `/bitrix/.settings.php`.

3. Добавьте новое подключение в секцию `connections`:

```php
'connections' => [
    'value' => [
        'default' => [
            'className' => \Bitrix\Main\DB\MysqliConnection::class,
            // ... настройки существующего подключения в БД
        ],
        'custom.memcached' => [
            'className' => \Bitrix\Main\Data\MemcachedConnection::class,
            'port' => 11211,
            'host' => '127.0.0.1',
        ],
        'custom2.memcached' => [
            'className' => \Bitrix\Main\Data\MemcachedConnection::class,
            'port' => 11211,
            'host' => '127.0.0.4',
        ],
    ],
    'readonly' => true,
]
```

### Как распределить нагрузку между серверами Memcached

Перечислите серверы Memcached в параметре `servers`. Ключ `weight` задает вес сервера. По умолчанию вес равен `1`, поэтому без ключа `weight` серверы получают одинаковый вес.

Если рядом с `servers` заданы `host` и `port`, ядро добавляет этот сервер в начало списка.

**Пример.** Соединение `custom.memcached` подключает два сервера с одинаковым весом:

```php
'connections' => [
    'value' => [
        'default' => [
            'className' => \Bitrix\Main\DB\MysqliConnection::class,
            // ... настройки существующего подключения в БД
        ],
        'custom.memcached' => [
            'className' => \Bitrix\Main\Data\MemcachedConnection::class,
            'servers' => [
                [
                    'port' => 11211,
                    'host' => '127.0.0.1',
                    'weight' => 1,
                ],
                [
                    'port' => 11211,
                    'host' => '127.0.0.2',
                    'weight' => 1,
                ],
            ],
        ],
    ],
    'readonly' => true,
]
```

### Как получить и использовать соединение с Memcached

Соединение получают по его имени методом [`Application::getConnection()`](../api-reference/main/application/get-connection.md). Если соединения с таким именем нет в секции `connections`, метод возвращает `null`. Все ключи соединения описаны в статье [Конфигурация](configuration.md#key-value).

С Memcached работают двумя способами:

-  через методы `get()` и `set()` объекта `MemcachedConnection`,

-  через нативный объект `\Memcached` из метода `getResource()`.

**Пример.** Соединение `custom.memcached` записывает и читает ключ, затем получает статистику серверов через нативный объект:

```php
/**
 * @var \Bitrix\Main\Data\MemcachedConnection $connection
 */
$connection = \Bitrix\Main\Application::getConnection('custom.memcached');
$connection->set('foo', 'bar'); // true
$value = $connection->get('foo'); // 'bar'

/**
 * Можно получить объект подключения напрямую
 *
 * @var \Memcached
 */
$resource = $connection->getResource();
$stats = $resource->getStats(); // массив статистики по серверам
```

Класс `MemcachedConnection` предоставляет методы `get()` и `set()` и подключается к серверу при первом вызове. Метод `set()` возвращает `true` после записи. Метод `get()` возвращает сохраненное значение, для отсутствующего ключа — `false`. Массивы сохраняются и читаются без ручной сериализации.

Для остальных методов расширения получите объект `\Memcached` методом `getResource()`. Каждый вызов метода создает новый объект подключения, поэтому получите объект один раз и сохраните его в переменной.
