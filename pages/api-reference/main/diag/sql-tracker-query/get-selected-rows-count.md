---
title: Получить число выбранных строк SqlTrackerQuery::getSelectedRowsCount
description: Метод SqlTrackerQuery::getSelectedRowsCount возвращает число строк, которые выбрал запрос.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getSelectedRowsCount` возвращает число строк, которые выбрал запрос. Конструктор [Result](../../db/result/index.md) задает это значение, когда соединение создает результат запроса.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getSelectedRowsCount(): int
```

## Возвращаемое значение

Метод возвращает число строк `int`. Если запрос не выбирает строки или завершился ошибкой, метод возвращает `0`.

## Примеры

**Пример.** Код выполняет запрос и выводит число выбранных строк. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTracker(true);

try
{
    $result = $connection->query('SELECT 1 AS ID UNION SELECT 2');
}
finally
{
    $connection->stopTracker();
}

echo $result->getTrackerQuery()->getSelectedRowsCount();
```

Код выведет `2`.

Число известно сразу после запроса, до чтения строк.

## Смотрите также

- [SqlTrackerQuery::setSelectedRowsCount](set-selected-rows-count.md)
- [SqlTrackerQuery::getFetchedRowsCount](get-fetched-rows-count.md)
