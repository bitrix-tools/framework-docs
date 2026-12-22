---
title: Задать число выбранных строк SqlTrackerQuery::setSelectedRowsCount
description: Метод SqlTrackerQuery::setSelectedRowsCount задает число строк, которые выбрал запрос.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setSelectedRowsCount` задает число строк, которые выбрал запрос. Конструктор [Result](../../db/result/index.md) вызывает его и передает результат метода [Result::getSelectedRowsCount](../../db/result/get-selected-rows-count.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setSelectedRowsCount(int $count): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| count\* | `int` | Задает число выбранных строк |

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код задает число выбранных строк и выводит его:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = (new SqlTracker())->getNewTrackerQuery();
$query->setSelectedRowsCount(25);

echo $query->getSelectedRowsCount();
```

Код выведет `25`.

## Смотрите также

- [SqlTrackerQuery::getSelectedRowsCount](get-selected-rows-count.md)
