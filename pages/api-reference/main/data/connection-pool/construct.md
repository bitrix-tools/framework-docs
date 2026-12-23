---
title: Создать отдельный пул соединений ConnectionPool::__construct
description: Конструктор ConnectionPool::__construct создает пустой пул соединений, который не связан с пулом приложения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ConnectionPool::__construct` создает пустой пул соединений. Обычно создавать пул не нужно. Метод [Application::getConnectionPool](../../application/get-connection-pool.md) возвращает пул приложения, с которым работает ядро.

Отдельный пул подходит, если соединение нужно только одному классу. Например, в MySQL модуль CRM так создает соединение для блокировок. Другой код не получит это соединение по имени и не заменит его.

Сигнатура метода в классе `Bitrix\Main\Data\ConnectionPool`:

```php
public function __construct()
```

## Особенности

- Отдельный пул читает ту же секцию `connections` файла `.settings.php`, но создает свои объекты соединений. Новый пул не использует настройки, которые код задал методом [setConnectionParameters](set-connection-parameters.md) другого пула.
- Ядро не закрывает подключения отдельного пула в конце запроса к сайту. Вызовите метод [disconnect](disconnect.md) сами. Не вызывайте его, если в PostgreSQL пул хранит копию соединения по умолчанию. Причина — на странице метода [cloneConnection](clone-connection.md).
- Сервер для SQL-запроса всегда выбирает пул приложения, даже если соединение создал отдельный пул. Поэтому вызывайте методы [useMasterOnly](use-master-only.md) и [ignoreDml](ignore-dml.md) у пула приложения.

## Примеры

**Пример для MySQL.** Код создает отдельный пул, а в нем — соединение `demo_api_lock` с настройками соединения по умолчанию. Затем код проверяет, есть ли соединение с таким именем в пуле приложения:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\ConnectionPool;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pool = new ConnectionPool();

try
{
    $connection = $pool->cloneConnection(ConnectionPool::DEFAULT_CONNECTION_NAME, 'demo_api_lock');

    var_dump($pool->getConnection('demo_api_lock') === $connection);
    var_dump(Application::getConnection('demo_api_lock'));
}
finally
{
    $pool->disconnect();
}
```

Код выведет `bool(true)` и `NULL`.

## Смотрите также

- [Application::getConnectionPool](../../application/get-connection-pool.md)
- [ConnectionPool::cloneConnection](clone-connection.md)
- [ConnectionPool::disconnect](disconnect.md)
