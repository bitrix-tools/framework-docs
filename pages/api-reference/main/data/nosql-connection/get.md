---
title: Получить значение по ключу NosqlConnection::get
description: Метод NosqlConnection::get возвращает значение из NoSQL-хранилища по ключу и подключается к серверу, если подключения нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NosqlConnection::get` возвращает значение из NoSQL-хранилища по ключу. Реализации для Redis, Memcache и Memcached сначала подключаются к серверу, если подключения нет.

Сигнатура метода в классе `Bitrix\Main\Data\NosqlConnection`:

```php
abstract public function get($key);
```

Метод абстрактный — наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Результат зависит от класса соединения:

| Класс соединения | Что возвращает |
| --- | --- |
| `RedisConnection`, `MemcacheConnection`, `MemcachedConnection` | Результат метода `get` расширения PHP. Это сохраненное значение или `false`, если ключа нет |
| `HsphpReadConnection` | Всегда `null` |

По результату метода нельзя отличить сохраненное значение `false` от отсутствующего ключа.

## Исключения

Базовый класс не выбрасывает исключений. Реализации ведут себя по-разному, если сервер недоступен:

| Класс соединения | Что происходит |
| --- | --- |
| `RedisConnection` с одним сервером | Расширение выбрасывает исключение `RedisException` |
| `RedisConnection` с несколькими серверами | Если недоступны все серверы, расширение выбрасывает исключение `RedisClusterException` |
| `MemcacheConnection` с одним сервером | PHP выбрасывает ошибку `Error`, потому что ресурс подключения равен `null` |
| `MemcacheConnection` с несколькими серверами | Метод возвращает `false`, как для отсутствующего ключа |
| `MemcachedConnection` | Метод возвращает `false`, как для отсутствующего ключа |

Если в настройках соединения нет ни одного сервера, классы `RedisConnection`, `MemcacheConnection` и `MemcachedConnection` выбрасывают исключение `Bitrix\Main\NotSupportedException`.

## Примеры

**Пример.** Код получает соединение `custom.redis` из секции `connections` файла `.settings.php`, сохраняет массив под ключом `demo_api_unit` и читает его. В `finally` код удаляет ключ через объект расширения:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection('custom.redis');

if ($connection === null)
{
    echo 'Соединение custom.redis не настроено';
}
else
{
    try
    {
        $connection->set('demo_api_unit', ['CODE' => 'kg']);
        echo $connection->get('demo_api_unit')['CODE'];
    }
    finally
    {
        $connection->getResource()->del('demo_api_unit');
    }
}
```

Если соединение настроено, код выведет `kg`. Если соединения с таким именем нет — `Соединение custom.redis не настроено`.

Как настроить соединение, описано в статье [NoSQL](../../../../database/nosql.md).

## Смотрите также

- [NosqlConnection::set](set.md)
- [Connection::getResource](../connection/get-resource.md)
