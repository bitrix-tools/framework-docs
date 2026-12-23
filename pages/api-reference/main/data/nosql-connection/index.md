---
title: NosqlConnection — основа соединения с NoSQL-хранилищем
description: 'Абстрактный класс Bitrix\Main\Data\NosqlConnection — основа соединений с Redis, Memcache и Memcached. Класс добавляет к соединению методы get и set.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `NosqlConnection` — общая основа соединений с NoSQL-хранилищами. Класс наследует [Connection](../connection/index.md) и объявляет два абстрактных метода — [get](get.md) и [set](set.md).

Код приложения получает готовое соединение по имени методом [Application::getConnection](../../application/get-connection.md). Задайте имя и настройки в секции `connections` файла `.settings.php` или методом [ConnectionPool::setConnectionParameters](../connection-pool/set-connection-parameters.md).

Используйте `NosqlConnection` как тип параметра, если коду подходит любое хранилище. Наследуйте класс, чтобы подключить хранилище, для которого в ядре нет реализации.

Для кеша и сессий соединение не нужно. Их хранилища задают в секциях `cache` и `session`. Подробнее — в статье [NoSQL](../../../../database/nosql.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [get](get.md) | Возвращает значение по ключу | |
| [set](set.md) | Сохраняет значение по ключу | |

## Реализации {#implementations}

| Класс | Хранилище | Ресурс подключения | Что нужно для работы |
| --- | --- | --- | --- |
| `Bitrix\Main\Data\RedisConnection` | Redis | Объект `Redis`, для нескольких серверов — `RedisCluster` | Расширение PHP `redis` |
| `Bitrix\Main\Data\MemcacheConnection` | Memcache | Объект `Memcache` | Расширение PHP `memcache` |
| `Bitrix\Main\Data\MemcachedConnection` | Memcached | Объект `Memcached` | Расширение PHP `memcached` |
| `Bitrix\Main\Data\HsphpReadConnection` | HandlerSocket | Объект `HSPHP\ReadSocket` | Библиотека HSPHP |

Классы `RedisConnection`, `MemcacheConnection` и `MemcachedConnection` создают подключение через свой [конфигуратор](../configurator/connection-configurator/index.md#implementations). Если нужного расширения PHP нет, конструктор выбрасывает исключение `Bitrix\Main\NotSupportedException`.

Класс `HsphpReadConnection` не работает с ключами. Его методы `get` и `set` всегда возвращают `null`. Через этот класс ORM читает записи по первичному ключу. Подробнее — в статье [HandlerSocket](../../../../database/handlersocket.md).

## Как написать наследника {#extend}

Наследник реализует четыре абстрактных метода:

| Метод | Что должен сделать |
| --- | --- |
| [get](get.md) | Вернуть значение по ключу |
| [set](set.md) | Сохранить значение по ключу |
| `connectInternal()` | Подключиться, записать ресурс в свойство `$resource` и присвоить свойству `$isConnected` значение `true` |
| `disconnectInternal()` | Закрыть подключение и присвоить свойству `$isConnected` значение `false` |

Класс `Connection` объявляет методы `connectInternal` и `disconnectInternal` защищенными. Требования к ним — в разделе [Как написать наследника](../connection/index.md#extend) класса `Connection`.

Методы `get` и `set` должны сами подключаться к хранилищу, если подключения нет. Пул соединений создает объект, но не подключает его. Реализации ядра проверяют [isConnected](../connection/is-connected.md) и вызывают [connect](../connection/connect.md).

**Пример.** Класс `DemoMemoryConnection` хранит значения в массиве до конца запроса к сайту. Код задает для него настройки, получает соединение из пула, записывает значение и читает его:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\NosqlConnection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMemoryConnection extends NosqlConnection
{
    protected function connectInternal()
    {
        if (!$this->isConnected)
        {
            $this->resource = new ArrayObject();
            $this->isConnected = true;
        }
    }

    protected function disconnectInternal()
    {
        $this->resource = null;
        $this->isConnected = false;
    }

    public function get($key)
    {
        if (!$this->isConnected())
        {
            $this->connect();
        }

        return $this->resource[$key] ?? false;
    }

    public function set($key, $value)
    {
        if (!$this->isConnected())
        {
            $this->connect();
        }

        $this->resource[$key] = $value;

        return true;
    }
}

Application::getInstance()
    ->getConnectionPool()
    ->setConnectionParameters('demo_api_memory', ['className' => DemoMemoryConnection::class])
;

$connection = Application::getConnection('demo_api_memory');

$connection->set('unit', 'kg');

var_dump($connection->get('unit'));
var_dump($connection->get('priority'));
```

Код выведет `string(2) "kg"` и `bool(false)`.

## Наследование {#inheritance}

Класс наследует [Connection](../connection/index.md). Методы подключения, настроек и ресурса работают так же, как в [базовом классе](../connection/index.md#methods).

Чтобы выполнить команду хранилища, для которой у соединения нет метода, получите ресурс методом [getResource](../connection/get-resource.md). У `RedisConnection`, `MemcacheConnection` и `MemcachedConnection` каждый вызов `getResource` создает новое подключение, поэтому сохраните ресурс в переменную.

## Смотрите также

- [Connection](../connection/index.md)
- [ConnectionPool](../connection-pool/index.md)
- [ConnectionConfigurator](../configurator/connection-configurator/index.md)
- [NoSQL](../../../../database/nosql.md)
