---
title: Прибавить размер строки SqlTrackerQuery::addLength
description: Метод SqlTrackerQuery::addLength прибавляет размер прочитанной строки результата к размеру выборки запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::addLength` прибавляет размер прочитанной строки к размеру выборки запроса. Метод [Result::fetchRaw](../../db/result/fetch-raw.md) вызывает его для каждой прочитанной строки и передает результат метода [Result::getLength](../../db/result/get-length.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function addLength(int $length)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| length\* | `int` | Задает размер строки в байтах |

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код дважды прибавляет размер строки и выводит размер выборки:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = (new SqlTracker())->getNewTrackerQuery();

$query->addLength(10);
$query->addLength(5);

echo $query->getLength();
```

Код выведет `15`.

## Смотрите также

- [SqlTrackerQuery::getLength](get-length.md)
- [SqlTrackerQuery::incrementFetched](increment-fetched.md)
