---
title: Отобрать значения редактируемых колонок Columns::prepareEditableColumnsValues
description: Метод Grid\Column\Columns::prepareEditableColumnsValues оставляет в массиве только значения редактируемых колонок грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Columns::prepareEditableColumnsValues` отбирает из массива значения, которые пользователь может менять в гриде. Вызовите его перед сохранением строки, чтобы отбросить поля, которых нет среди редактируемых колонок.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Columns`:

```php
public function prepareEditableColumnsValues(array $values): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| values\* | `array` | Задает значения строки. Ключи — идентификаторы колонок |

## Возвращаемое значение

Метод возвращает массив в том же формате. В нем остаются только ключи редактируемых колонок. Порядок ключей совпадает с порядком колонок. Метод сохраняет значения `null`. Если подходящих ключей нет, массив пуст.

## Особенности

Метод не проверяет сами значения и права пользователя. Проверьте их до записи в базу данных.

## Примеры

**Пример.** Код отбирает значения из данных формы. Колонку `ID` нельзя редактировать, а колонки `ROLE` нет в гриде:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => [
                'name' => 'ID',
                'type' => Type::INT,
                'necessary' => true,
            ],
            'TITLE' => [
                'name' => 'Title',
                'default' => true,
                'editable' => true,
            ],
            'OWNER' => [
                'name' => 'Owner',
                'default' => true,
                'select' => ['OWNER_ID', 'OWNER_NAME'],
            ],
        ]);
    }
}

$columns = new Columns(new DemoUnitColumnsProvider());

$values = $columns->prepareEditableColumnsValues([
    'ID' => 15,
    'TITLE' => 'North',
    'ROLE' => 'admin',
]);

echo json_encode($values);
```

Код выведет `{"TITLE":"North"}`.

## Смотрите также

- [Columns::getColumn](get-column.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
