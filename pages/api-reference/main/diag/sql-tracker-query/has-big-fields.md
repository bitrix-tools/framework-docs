---
title: Проверить, есть ли колонки больших типов SqlTrackerQuery::hasBigFields
description: Метод SqlTrackerQuery::hasBigFields проверяет, есть ли в результате запроса колонки больших типов, например BLOB или JSON в MySQL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::hasBigFields` проверяет, есть ли в результате запроса колонки больших типов. Конструктор [Result](../../db/result/index.md) задает это значение, когда соединение создает результат запроса.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function hasBigFields(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если в результате есть колонки больших типов. Иначе метод возвращает `false`.

Реализация [Result::hasBigFields](../../db/result/has-big-fields.md) определяет, какие типы колонок большие. Для MySQL это типы `BLOB` и `TEXT` всех размеров и `JSON`. Расширение `mysqli` возвращает для колонок `TEXT` тот же тип, что и для колонок `BLOB`. Базовый класс `Result` и реализация для PostgreSQL всегда возвращают `false`.

## Примеры

**Пример.** Код выполняет запрос, который возвращает значение JSON, и проверяет, есть ли в результате колонки больших типов. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTracker(true);

try
{
    $result = $connection->query("SELECT JSON_OBJECT('code', 'kg') AS DATA");
}
finally
{
    $connection->stopTracker();
}

var_dump($result->getTrackerQuery()->hasBigFields());
```

Код выведет `bool(true)`.

## Смотрите также

- [SqlTrackerQuery::setHasBigFields](set-has-big-fields.md)
- [SqlTrackerQuery::getSelectedFieldsCount](get-selected-fields-count.md)
