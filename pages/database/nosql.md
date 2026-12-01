---
title: NoSQL
description: 'NoSQL. Работа с базой данных в Bitrix: лучшие практики, инструкция и примеры запросов.'
---

В рамках NoSQL-подхода Bitrix Framework поддерживает работу с key-value хранилищами:

-  Redis — для кеширования, управления сессиями и обработки очередей задач,

-  Memcached — только для кеширования данных.

Для быстрого чтения записей MySQL по первичному ключу в обход SQL ORM поддерживает протокол HandlerSocket. Подробнее читайте в статье [HandlerSocket](./handlersocket.md).

## Настройка Redis

1. Установите расширение Redis для PHP.

2. Откройте файл `/bitrix/.settings.php`.

3. Добавьте новое подключение в секцию `connections`:

```php
'connections' => [
    'value' => [
        'default' => [
            'className' => \Bitrix\Main\DB\MysqliConnection::class,
            // настройки существующего подключения в БД
        ],
        'custom.redis' => [
            'className' => \Bitrix\Main\Data\RedisConnection::class,
            'port' => 6379,
            'host' => '127.0.0.1',
            'serializer' => \Redis::SERIALIZER_IGBINARY,
        ],
        'custom2.redis' => [
            'className' => \Bitrix\Main\Data\RedisConnection::class,
            'port' => 6379,
            'host' => '127.0.0.4',
            'serializer' => \Redis::SERIALIZER_IGBINARY,
        ],
    ],
    'readonly' => true,
]
```

Разные подключения Redis — `custom.redis` и `custom2.redis` — можно использовать для разных целей или распределения нагрузки.

### Особенности Redis cluster

Redis поддерживает два подхода к организации кластера.

-  **Мультимастерная конфигурация — Multi-Master**. Несколько серверов Redis работают как равноправные мастер-узлы и могут принимать запись. Каждый мастер-узел может иметь собственные реплики — слейвы.

-  **Традиционная конфигурация — Master-Slave**. Все операции записи направляются на единственный мастер-узел. Слейвы будут копировать с него данные и обслуживать запросы на чтение.

### Как настроить Redis cluster в режиме Multi-Master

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

-  `serializer`  — определяет формат хранения данных,

-  `persistent` — управляет типом соединения,

-  `failover` — определяет поведение при сбое,

-  `timeout` — задает время ожидания соединения в секундах,

-  `readTimeout` — задает время ожидания ответа после соединения в секундах.

Секция `session` задает обработчик хранения сессий, а секция `connections` — именованные соединения для вызова [`Application::getConnection()`](../api-reference/main/application/get-connection.md). В текущем ядре параметр таймаута чтения в обеих секциях называется `readTimeout`. Обработчик сессий не использует ключ `read_timeout`.

### Как настроить Redis cluster в режиме Master-Slave

Задайте обработчик хранения сессий в секции `session` файла `/bitrix/.settings.php`, как в статье [Сессии](../framework/sessions.md).

1. Укажите основной сервер, который будет обрабатывать записи.

2. Redis обнаружит и задействует подключенные слейвы без дополнительных настроек.

```php
return [
    'session' => [
        'value' => [
            'mode' => 'default',
            'handlers' => [
                'general' => [
                    'type' => 'redis',
                    'servers' => [
                        [
                            'port' => '30015',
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

Bitrix Framework предоставляет два способа взаимодействия с Redis:

```php
/**
 * @var \Bitrix\Main\Data\RedisConnection $connection
 */
$connection = \Bitrix\Main\Application::getConnection('custom.redis');
$connection->set('foo', 'bar');
$connection->get('foo');

/**
 * Можно получить объект подключения напрямую
 *
 * @var \Redis
 */
$resource = $connection->getResource();
$resource->setnx('foo', 'bar');
```

Для большинства задач подходит `RedisConnection`-- этот способ безопаснее и интегрирован с фреймворком. Прямой доступ к методам Redis через `getResource()` нужен только для специфичных операций, недоступных через стандартный API.

## Настройка Memcached

1. Установите расширение Memcached для PHP.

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

### Особенности Memcached cluster

Чтобы распределить нагрузку между несколькими серверами Memcached, укажите их в параметре `servers`. Чем больше `weight` сервера, тем больше запросов он будет получать. Для равномерного распределения задайте одинаковые значения для всех серверов:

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

Bitrix Framework предлагает два подхода для работы с Memcached:

```php
/**
 * @var \Bitrix\Main\Data\MemcachedConnection $connection
 */
$connection = \Bitrix\Main\Application::getConnection('custom.memcached');
$connection->set('foo', 'bar');
$connection->get('foo');

/**
 * Можно получить объект подключения напрямую
 *
 * @var \Memcached
 */
$resource = $connection->getResource();
$resource->flush();
```

Для обычного кеширования используйте `MemcachedConnection`. Прямой доступ через `getResource()` позволяет использовать нативные методы Memcached и выполнять специфичные операции — такие как `flush()`.
