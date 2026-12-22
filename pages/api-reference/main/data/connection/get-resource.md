---
title: Получить ресурс подключения Connection::getResource
description: Метод Connection::getResource подключается к хранилищу данных, если подключения нет, и возвращает ресурс подключения, например объект mysqli.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Connection::getResource` возвращает ресурс подключения — объект или ресурс расширения PHP, через который соединение работает с сервером. Перед этим метод вызывает защищенный метод наследника `connectInternal`. Поэтому, если подключения нет, метод подключается.

Ресурс нужен для функции расширения PHP, у которой нет аналога среди методов соединения. Для SQL-запросов используйте методы [DB\Connection](../../db/connection/index.md).

Сигнатура метода в классе `Bitrix\Main\Data\Connection`:

```php
public function getResource()
```

## Возвращаемое значение

Метод возвращает то, что наследник записал в свойство `$resource`:

| Класс соединения | Ресурс |
| --- | --- |
| [MysqliConnection](../../db/mysqli-connection/index.md) | Объект `mysqli` |
| [PgsqlConnection](../../db/pgsql-connection/index.md) | Результат функции `pg_connect` или `pg_pconnect` |
| `RedisConnection` | Объект `Redis`, для нескольких серверов — `RedisCluster`. Если подключиться не удалось — `null` |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DB\ConnectionException` | Соединение [MysqliConnection](../../db/mysqli-connection/index.md) или [PgsqlConnection](../../db/pgsql-connection/index.md) еще не подключено и не смогло подключиться к серверу базы данных |

## Особенности

- Метод подключается и у соединения с отложенным подключением, потому что вызывает `connectInternal` напрямую, а не через [connect](connect.md).
- Классы `MemcacheConnection`, `MemcachedConnection` и `RedisConnection` в `connectInternal` не проверяют, есть ли подключение. Каждый вызов `getResource` у таких соединений создает новое подключение. Получите ресурс один раз и сохраните его в переменную.
- Не закрывайте подключение функцией расширения, например `mysqli::close`. Соединение не узнает об этом и продолжит считать себя подключенным.

## Примеры

**Пример.** Код получает ресурс соединения с базой данных по умолчанию и выводит его класс:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$resource = Application::getConnection()->getResource();

echo is_object($resource) ? get_class($resource) : get_resource_type($resource);
```

Код выведет `mysqli`.

На сайте с PostgreSQL код выведет класс, который вернула функция `pg_connect`.

## Смотрите также

- [Connection::connect](connect.md)
- [Connection::isConnected](is-connected.md)
- [MysqliConnection](../../db/mysqli-connection/index.md)
