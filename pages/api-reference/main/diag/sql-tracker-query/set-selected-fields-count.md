---
title: Задать число колонок SqlTrackerQuery::setSelectedFieldsCount
description: Метод SqlTrackerQuery::setSelectedFieldsCount задает число колонок результата запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setSelectedFieldsCount` задает число колонок результата запроса. Конструктор [Result](../../db/result/index.md) вызывает его и передает результат метода [Result::getFieldsCount](../../db/result/get-fields-count.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setSelectedFieldsCount(int $count): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| count\* | `int` | Задает число колонок |

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код задает число колонок и выводит его:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = (new SqlTracker())->getNewTrackerQuery();
$query->setSelectedFieldsCount(4);

echo $query->getSelectedFieldsCount();
```

Код выведет `4`.

## Смотрите также

- [SqlTrackerQuery::getSelectedFieldsCount](get-selected-fields-count.md)
