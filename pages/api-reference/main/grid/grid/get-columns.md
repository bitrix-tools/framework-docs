---
title: Получить колонки грида Grid::getColumns
description: Метод Grid\Grid::getColumns возвращает коллекцию колонок, которую создает наследник грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getColumns` возвращает коллекцию всех колонок грида, в том числе скрытых.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
final public function getColumns(): Columns
```

## Возвращаемое значение

Метод возвращает объект [Grid\Column\Columns](../column/columns/index.md). Грид создает его защищенным методом `createColumns` при первом вызове и затем возвращает тот же объект. Метод финальный (`final`) — наследник не может его переопределить.

## Примеры

**Пример.** Код выводит идентификаторы и названия колонок:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => ['name' => 'ID', 'sort' => 'ID', 'necessary' => true],
            'TITLE' => ['name' => 'Title', 'sort' => 'TITLE', 'default' => true],
            'QUANTITY' => ['name' => 'Quantity', 'sort' => 'QUANTITY'],
        ]);
    }
}

final class DemoUnitGrid extends Grid
{
    protected function createColumns(): Columns
    {
        return new Columns(new DemoUnitColumnsProvider($this->getSettings()));
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));

foreach ($grid->getColumns() as $column)
{
    echo $column->getId() . ': ' . $column->getName() . PHP_EOL;
}
```

Код выведет строки `ID: ID`, `TITLE: Title` и `QUANTITY: Quantity`.

## Смотрите также

- [Grid::prepareColumns](prepare-columns.md)
- [Grid::getVisibleColumnsIds](get-visible-columns-ids.md)
- [Как создать свой грид](index.md#create-grid)
