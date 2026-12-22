---
title: Получить число прочитанных строк SqlTrackerQuery::getFetchedRowsCount
description: Метод SqlTrackerQuery::getFetchedRowsCount возвращает число строк, которые код прочитал из результата запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getFetchedRowsCount` возвращает число строк, которые код прочитал из результата запроса. Сравните это число с числом выбранных строк, которое возвращает метод [getSelectedRowsCount](get-selected-rows-count.md). Если код читает намного меньше строк, чем выбирает запрос, добавьте в запрос ограничение.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getFetchedRowsCount(): int
```

## Возвращаемое значение

Метод возвращает число строк `int`. Если код не читал строки, метод возвращает `0`.

## Примеры

**Пример.** Код выбирает три строки, читает одну и выводит число выбранных и прочитанных строк. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTracker(true);

try
{
    $result = $connection->query('SELECT 1 AS ID UNION SELECT 2 UNION SELECT 3');
    $result->fetch();
}
finally
{
    $connection->stopTracker();
}

$query = $result->getTrackerQuery();
echo $query->getSelectedRowsCount() . ' selected, ' . $query->getFetchedRowsCount() . ' fetched';
```

Код выведет `3 selected, 1 fetched`.

## Смотрите также

- [SqlTrackerQuery::incrementFetched](increment-fetched.md)
- [SqlTrackerQuery::getSelectedRowsCount](get-selected-rows-count.md)
