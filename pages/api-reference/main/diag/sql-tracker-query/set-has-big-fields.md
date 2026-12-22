---
title: Задать, есть ли колонки больших типов SqlTrackerQuery::setHasBigFields
description: Метод SqlTrackerQuery::setHasBigFields задает, есть ли в результате запроса колонки больших типов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setHasBigFields` задает, есть ли в результате запроса колонки больших типов. Конструктор [Result](../../db/result/index.md) вызывает его и передает результат метода [Result::hasBigFields](../../db/result/has-big-fields.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setHasBigFields(bool $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `bool` | Задает, есть ли в результате колонки больших типов. Значение `true` означает, что такие колонки есть |

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код задает признак колонок больших типов и выводит его:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = (new SqlTracker())->getNewTrackerQuery();
$query->setHasBigFields(true);

var_dump($query->hasBigFields());
```

Код выведет `bool(true)`.

## Смотрите также

- [SqlTrackerQuery::hasBigFields](has-big-fields.md)
