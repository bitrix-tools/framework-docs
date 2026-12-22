---
title: Записать значение через ArrayAccess SqlTrackerQuery::offsetSet
description: Метод SqlTrackerQuery::offsetSet ничего не делает. Запись $query[$offset] = $value не меняет объект запроса и не выдает ошибку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::offsetSet` реализует запись `$query[$offset] = $value`, но ничего не делает. Объект не меняется, и PHP не выдает ошибку. Чтобы изменить сведения о запросе, вызовите методы записи, например [setTime](set-time.md) или [setSql](set-sql.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function offsetSet($offset, $value): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `mixed` | Задает ключ. Метод не использует значение |
| value\* | `mixed` | Задает значение. Метод не использует значение |

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код пробует записать время через ключ `TIME`, затем задает его методом [setTime](set-time.md):

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = (new SqlTracker())->getNewTrackerQuery();

$query['TIME'] = 0.5;
echo $query->getTime() . PHP_EOL;

$query->setTime(0.5);
echo $query->getTime();
```

Код выведет:

```text
0
0.5
```

Запись через ключ не изменила время, а метод `setTime` изменил его.

## Смотрите также

- [SqlTrackerQuery::offsetUnset](offset-unset.md)
- [SqlTrackerQuery::setTime](set-time.md)
