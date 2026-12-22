---
title: Подключиться к хранилищу Connection::connect
description: Метод Connection::connect сбрасывает признак подключения и подключается к хранилищу данных через метод наследника connectInternal.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Connection::connect` подключается к хранилищу данных. Метод сбрасывает признак подключения в `false` и вызывает защищенный метод наследника `connectInternal`. Подробнее — в разделе [Как написать наследника](index.md#extend).

Обычно вызывать метод не нужно. Методы [getResource](get-resource.md) и методы запросов наследников подключаются сами, если подключения нет.

Сигнатура метода в классе `Bitrix\Main\Data\Connection`:

```php
public function connect()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

Базовый класс не выбрасывает исключений. Исключение может выбросить метод `connectInternal` наследника.

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DB\ConnectionException` | Соединение [MysqliConnection](../../db/mysqli-connection/index.md) или [PgsqlConnection](../../db/pgsql-connection/index.md) не смогло подключиться к серверу базы данных |

## Особенности

- В реализациях ядра метод открывает новое подключение, даже если соединение уже подключено. Соединение заменяет прежний ресурс новым и не закрывает его само. PHP закрывает старое подключение, когда освобождает прежний ресурс. Чтобы переподключиться, сначала закройте подключение методом [disconnect](disconnect.md).
- Соединение с базой данных [DB\Connection](../../db/connection/index.md) с отложенным подключением не подключается, а только сбрасывает признак. Первый запрос откроет подключение. Метод [DB\Connection::isDeferred](../../db/connection/is-deferred.md) показывает, отложено ли подключение. Если в настройках нет ключа `options`, соединение с базой данных откладывает подключение.
- Не вызывайте метод у соединения по умолчанию. Его использует весь остальной код запроса.

## Примеры

**Пример.** Код создает в пуле соединение `demo_api_connection` с настройками соединения по умолчанию, но без отложенного подключения. Затем код подключает соединение и закрывает его в `finally`:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection =
    Application::getInstance()
        ->getConnectionPool()
        ->cloneConnection('default', 'demo_api_connection', ['options' => 0])
;

try
{
    var_dump($connection->isConnected());

    $connection->connect();
    var_dump($connection->isConnected());
}
finally
{
    $connection->disconnect();
}
```

Код выведет `bool(false)` и `bool(true)`.

## Смотрите также

- [Connection::disconnect](disconnect.md)
- [Connection::isConnected](is-connected.md)
- [DB\Connection::isDeferred](../../db/connection/is-deferred.md)
