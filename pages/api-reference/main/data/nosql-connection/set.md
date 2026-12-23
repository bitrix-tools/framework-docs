---
title: Сохранить значение по ключу NosqlConnection::set
description: Метод NosqlConnection::set сохраняет значение в NoSQL-хранилище по ключу и подключается к серверу, если подключения нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NosqlConnection::set` сохраняет значение в NoSQL-хранилище по ключу. Реализации для Redis, Memcache и Memcached сначала подключаются к серверу, если подключения нет.

Сигнатура метода в классе `Bitrix\Main\Data\NosqlConnection`:

```php
abstract public function set($key, $value);
```

Метод абстрактный — наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ |
| value\* | `mixed` | Задает значение. Реализации для Redis, Memcache и Memcached сохраняют и массивы. Сериализовать массивы не нужно |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Результат зависит от класса соединения:

| Класс соединения | Что возвращает |
| --- | --- |
| `RedisConnection`, `MemcacheConnection`, `MemcachedConnection` | Результат метода `set` расширения PHP. Это `true`, если сервер сохранил значение |
| `HsphpReadConnection` | Всегда `null`. Метод не сохраняет значение |

Как реализации ведут себя, если сервер недоступен, описано на странице метода [get](get.md). Если при недоступном сервере метод `get` возвращает `false`, метод `set` тоже возвращает `false`.

## Особенности

- Метод не принимает срок хранения. Чтобы задать срок, получите объект расширения методом [getResource](../connection/get-resource.md) и вызовите метод этого объекта.
- Хранилище может быть общим для кеша, сессий и другого кода. Добавляйте к ключам свой префикс, чтобы не перезаписать другие данные.

## Примеры

**Пример.** Код получает соединение `custom.redis` из секции `connections` файла `.settings.php`, сохраняет значение и выводит результат метода. В `finally` код удаляет ключ через объект расширения:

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
        var_dump($connection->set('demo_api_unit', 'kg'));
    }
    finally
    {
        $connection->getResource()->del('demo_api_unit');
    }
}
```

Если соединение настроено, код выведет `bool(true)`. Если соединения с таким именем нет — `Соединение custom.redis не настроено`.

Как настроить соединение, описано в статье [NoSQL](../../../../database/nosql.md).

## Смотрите также

- [NosqlConnection::get](get.md)
- [Connection::getResource](../connection/get-resource.md)
