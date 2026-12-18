---
title: Задать идентификатор Column::setId
description: Метод Grid\Column\Column::setId задает идентификатор колонки грида и удаляет пробелы по краям.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::setId` задает идентификатор колонки. Коллекция [Columns](../columns/index.md) находит колонку по идентификатору, а грид по нему связывает колонку со значениями в данных строки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function setId(string $id): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Задает идентификатор колонки. Метод удаляет пробелы по краям |

## Возвращаемое значение

Метод возвращает тот же объект `Column`, поэтому вызовы можно объединить в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentNullException` | Аргумент `id` после удаления пробелов пустой или равен `'0'` |

## Особенности

- Метод не меняет поля для запроса. Если поля задал конструктор по старому идентификатору, метод [getSelect](get-select.md) возвращает старое значение. Задайте поля заново методом [setSelect](set-select.md).
- Метод не меняет имя поля в настройке редактирования. Настройка из `setEditable(true)` хранит идентификатор, который был у колонки в момент вызова.

## Примеры

**Пример.** Код меняет идентификатор колонки и показывает, что поля для запроса остались прежними:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE');
$column->setId(' COST ');

echo $column->getId() . PHP_EOL;
echo implode(', ', $column->getSelect());
```

Код выведет:

```text
COST
PRICE
```

## Смотрите также

- [Column::getId](get-id.md)
- [Column::setSelect](set-select.md)
