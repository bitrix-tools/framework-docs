---
title: Connection — основа соединения с хранилищем данных
description: Абстрактный класс Bitrix\Main\Data\Connection — основа соединений с базой данных и NoSQL-хранилищами. Класс хранит настройки, ресурс подключения и признак подключения.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Connection` — общая основа всех соединений ядра с базой данных и с хранилищами Memcache, Memcached и Redis. Класс хранит настройки соединения, ресурс подключения и признак, подключено ли соединение. Наследник решает, как подключаться.

Код приложения не создает объект соединения — это делает пул соединений. Пул берет настройки из раздела `connections` файла `.settings.php`, создает объект класса из ключа `className` и передает настройки в конструктор. Пул добавляет к настройкам ключ `name` с именем соединения. Метод [Application::getConnection](../../application/get-connection.md) возвращает соединение с базой данных по умолчанию. Чтобы получить соединение по имени, вызовите метод [getConnection](../connection-pool/get-connection.md) у пула из [Application::getConnectionPool](../../application/get-connection-pool.md).

Для SQL-запросов используйте методы [DB\Connection](../../db/connection/index.md). Методы этого класса нужны, когда код открывает или закрывает подключение сам либо работает с ресурсом подключения напрямую.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [connect](connect.md) | Подключается к хранилищу данных | |
| [disconnect](disconnect.md) | Закрывает подключение | |
| [getResource](get-resource.md) | Возвращает ресурс подключения и подключается, если подключения нет | |
| [isConnected](is-connected.md) | Проверяет, подключено ли соединение | |
| [getConfiguration](get-configuration.md) | Возвращает массив настроек соединения | |
| [getMaxAllowedPacket](get-max-allowed-packet.md) | Возвращает наибольший размер пакета для обмена с сервером | |

## Наследники {#implementations}

| Класс | Описание |
| --- | --- |
| [DB\Connection](../../db/connection/index.md) | Абстрактный класс соединения с базой данных. Реализации — [MysqliConnection](../../db/mysqli-connection/index.md) и [PgsqlConnection](../../db/pgsql-connection/index.md) |
| [Bitrix\Main\Data\NosqlConnection](../nosql-connection/index.md) | Абстрактный класс соединения с NoSQL-хранилищем. Добавляет абстрактные методы `get` и `set`. Реализации — `MemcacheConnection`, `MemcachedConnection`, `RedisConnection` и `HsphpReadConnection` из того же пространства имен |

## Как написать наследника {#extend}

Наследник реализует два защищенных абстрактных метода:

| Метод | Что должен сделать |
| --- | --- |
| `connectInternal()` | Подключиться, записать ресурс в свойство `$resource` и присвоить свойству `$isConnected` значение `true`. Метод [getResource](get-resource.md) вызывает `connectInternal` при каждом обращении. Поэтому, если подключение уже есть, `connectInternal` должен сразу завершиться |
| `disconnectInternal()` | Закрыть подключение и присвоить свойству `$isConnected` значение `false` |

Базовый класс не меняет признак подключения сам. Только метод [connect](connect.md) сбрасывает его в `false` перед вызовом `connectInternal`.

Конструктор принимает массив настроек и сохраняет его в свойство `$configuration`. Если наследник объявляет свой конструктор, этот конструктор должен вызвать `parent::__construct($configuration)`. Иначе метод [getConfiguration](get-configuration.md) вернет `null`.

Наследник переопределяет метод [getMaxAllowedPacket](get-max-allowed-packet.md), если сервер ограничивает размер пакета.

**Пример.** Класс `DemoMemoryConnection` подключается к потоку PHP в памяти. Код подключается, пишет строку в поток и закрывает подключение:

```php
<?php
use Bitrix\Main\Data\Connection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMemoryConnection extends Connection
{
    protected function connectInternal()
    {
        if ($this->isConnected)
        {
            return;
        }

        $this->resource = fopen('php://memory', 'w+');
        $this->isConnected = ($this->resource !== false);
    }

    protected function disconnectInternal()
    {
        if ($this->isConnected)
        {
            fclose($this->resource);
            $this->isConnected = false;
        }
    }
}

$connection = new DemoMemoryConnection(['name' => 'demo_api_memory']);

fwrite($connection->getResource(), 'kg');
var_dump($connection->isConnected());

$connection->disconnect();
var_dump($connection->isConnected());
echo $connection->getConfiguration()['name'];
```

Код выведет `bool(true)`, `bool(false)` и `demo_api_memory`.

Метод `getResource` сам подключил соединение. Метод `disconnect` сбросил признак подключения.

## Смотрите также

- [DB\Connection](../../db/connection/index.md)
- [Application::getConnection](../../application/get-connection.md)
- [Application::getConnectionPool](../../application/get-connection-pool.md)
