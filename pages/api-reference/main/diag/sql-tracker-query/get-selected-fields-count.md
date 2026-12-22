---
title: Получить число колонок SqlTrackerQuery::getSelectedFieldsCount
description: Метод SqlTrackerQuery::getSelectedFieldsCount возвращает число колонок результата запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getSelectedFieldsCount` возвращает число колонок результата запроса. По этому числу можно найти запросы, которые выбирают все колонки таблицы вместо нужных.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getSelectedFieldsCount(): int
```

## Возвращаемое значение

Метод возвращает число колонок `int`. Если запрос не выбирает колонки или завершился ошибкой, метод возвращает `0`.

## Примеры

**Пример.** Код выполняет запрос с тремя колонками и выводит их число. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTracker(true);

try
{
    $result = $connection->query("SELECT 1 AS ID, 'kg' AS CODE, 1000 AS RATE");
}
finally
{
    $connection->stopTracker();
}

echo $result->getTrackerQuery()->getSelectedFieldsCount();
```

Код выведет `3`.

## Смотрите также

- [SqlTrackerQuery::setSelectedFieldsCount](set-selected-fields-count.md)
- [SqlTrackerQuery::hasBigFields](has-big-fields.md)
