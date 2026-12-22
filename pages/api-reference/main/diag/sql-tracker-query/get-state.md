---
title: Получить этап страницы SqlTrackerQuery::getState
description: Метод SqlTrackerQuery::getState возвращает код этапа страницы, на котором классический API выполнил запрос. Для запросов D7 метод возвращает пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getState` возвращает код этапа страницы, на котором выполнен запрос. Тот же код этапа можно прочитать по ключу `BX_STATE` при доступе к объекту как к массиву. Панель отладки по этому коду распределяет запросы по частям страницы.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getState()
```

## Возвращаемое значение

Метод возвращает код этапа `string`. Список кодов — на странице [setState](set-state.md).

Только классический API задает этап, когда записывает в трассировщик запрос `$DB->Query`. Для запросов D7 через метод [Connection::query](../../db/connection/query.md) метод возвращает пустую строку. Панель отладки относит запрос с пустым этапом к этапу предыдущего запроса.

## Примеры

**Пример.** Код выполняет запрос D7 и выводит этап запроса. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTracker(true);

try
{
    $result = $connection->query('SELECT 1');
}
finally
{
    $connection->stopTracker();
}

var_dump($result->getTrackerQuery()->getState());
```

Код выведет `string(0) ""`.

## Смотрите также

- [SqlTrackerQuery::setState](set-state.md)
- [SqlTrackerQuery::offsetGet](offset-get.md)
