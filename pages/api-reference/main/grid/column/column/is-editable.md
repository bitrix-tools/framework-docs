---
title: Проверить, можно ли редактировать колонку Column::isEditable
description: Метод Grid\Column\Column::isEditable проверяет, задана ли у колонки грида настройка редактирования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::isEditable` проверяет, можно ли редактировать значения колонки в гриде.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function isEditable(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если у колонки есть настройка редактирования — объект, который возвращает метод [getEditable](get-editable.md). Иначе метод возвращает `false`.

Метод [Columns::prepareEditableColumnsValues](../columns/prepare-editable-columns-values.md) отбирает значения из данных формы по результату `isEditable`.

## Примеры

**Пример.** Код выводит идентификаторы колонок, которые можно редактировать:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$columns = [
    new Column('ID'),
    new Column('TITLE', ['editable' => true]),
    new Column('CODE', ['editable' => false]),
];

foreach ($columns as $column)
{
    echo $column->getId() . ': ' . ($column->isEditable() ? 'yes' : 'no') . PHP_EOL;
}
```

Код выведет:

```text
ID: no
TITLE: yes
CODE: no
```

## Смотрите также

- [Column::setEditable](set-editable.md)
- [Column::getEditable](get-editable.md)
- [Columns::prepareEditableColumnsValues](../columns/prepare-editable-columns-values.md)
