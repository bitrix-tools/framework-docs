---
title: Закрыть подключения к базам данных ConnectionPool::disconnect
description: Метод ConnectionPool::disconnect закрывает подключения всех соединений пула с базами данных. Подключения к NoSQL-хранилищам остаются открытыми.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionPool::disconnect` закрывает подключения всех соединений пула с базами данных. Для этого метод вызывает [disconnect](../connection/disconnect.md) у каждого соединения класса [DB\Connection](../../db/connection/index.md).

Для пула приложения вызывать метод не нужно. Ядро делает это само в конце запроса к сайту в методе [Application::terminate](../../application/terminate.md). Вызывайте метод у пула, который создали [конструктором](construct.md).

Сигнатура метода в классе `Bitrix\Main\Data\ConnectionPool`:

```php
public function disconnect()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Подключения к NoSQL-хранилищам остаются открытыми. Чтобы закрыть такое подключение, вызовите метод [disconnect](../connection/disconnect.md) у самого соединения.
- Постоянные подключения остаются открытыми. Метод [DB\Connection::isPersistent](../../db/connection/is-persistent.md) показывает, постоянное ли подключение.
- Объекты соединений остаются в пуле. Следующий запрос через соединение снова открывает подключение.
- Метод не закрывает подключения соединений, которые код заменил в пуле через [setConnectionParameters](set-connection-parameters.md) или [cloneConnection](clone-connection.md).
- В PostgreSQL соединения с одинаковыми настройками используют одно подключение, даже если хранятся в разных пулах. Если закрыть подключения отдельного пула с копией соединения по умолчанию, запросы через соединение по умолчанию завершатся ошибкой.

## Примеры

**Пример для MySQL.** Код создает отдельный пул с соединением без постоянного подключения, выполняет запрос и закрывает подключения пула:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\ConnectionPool;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pool = new ConnectionPool();
$connection = $pool->cloneConnection('default', 'demo_api_connection', ['options' => 0]);

$applicationPool = Application::getInstance()->getConnectionPool();
$applicationPool->useMasterOnly(true);

try
{
    $connection->queryScalar('SELECT 1');
    var_dump($connection->isConnected());
}
finally
{
    $applicationPool->useMasterOnly(false);
    $pool->disconnect();
}

var_dump($connection->isConnected());
var_dump($pool->getConnection('demo_api_connection') === $connection);
```

Код выведет `bool(true)`, `bool(false)` и `bool(true)`.

Подключение закрыто, но объект соединения остался в пуле.

## Смотрите также

- [Connection::disconnect](../connection/disconnect.md)
- [Application::terminate](../../application/terminate.md)
- [DB\Connection::isPersistent](../../db/connection/is-persistent.md)
