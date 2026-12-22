---
title: Закрыть подключение Connection::disconnect
description: Метод Connection::disconnect закрывает подключение к хранилищу данных через метод наследника disconnectInternal.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Connection::disconnect` закрывает подключение к хранилищу данных. Для этого метод вызывает защищенный метод наследника `disconnectInternal`. Подробнее — в разделе [Как написать наследника](index.md#extend).

Сигнатура метода в классе `Bitrix\Main\Data\Connection`:

```php
public function disconnect()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Реализации ядра ничего не делают, если подключения нет.
- Соединение с базой данных [DB\Connection](../../db/connection/index.md) не закрывает постоянное подключение. Метод [DB\Connection::isPersistent](../../db/connection/is-persistent.md) показывает, постоянное ли подключение.
- После закрытия соединение с базой данных снова подключается при следующем запросе.
- Не закрывайте соединение по умолчанию из [Application::getConnection](../../application/get-connection.md). Его использует весь остальной код запроса. Ядро само закрывает соединения с базами данных в конце запроса в методе [Application::terminate](../../application/terminate.md).

## Примеры

**Пример.** Код создает в пуле соединение `demo_api_connection` с настройками соединения по умолчанию, но без постоянного и отложенного подключения. Код выполняет запрос и закрывает подключение. Следующий запрос снова подключает соединение:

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
    $connection->queryScalar('SELECT 1');

    $connection->disconnect();
    var_dump($connection->isConnected());

    $connection->queryScalar('SELECT 1');
    var_dump($connection->isConnected());
}
finally
{
    $connection->disconnect();
}
```

Код выведет `bool(false)` и `bool(true)`.

## Смотрите также

- [Connection::connect](connect.md)
- [Connection::isConnected](is-connected.md)
- [DB\Connection::isPersistent](../../db/connection/is-persistent.md)
