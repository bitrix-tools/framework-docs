---
title: Получить колонки для вывода Grid::prepareColumns
description: Метод Grid\Grid::prepareColumns возвращает массив колонок грида для параметра COLUMNS компонента main.ui.grid.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::prepareColumns` возвращает колонки для параметра `COLUMNS` компонента `main.ui.grid`. Класс [ComponentParams](../component/component-params/index.md) сам вызывает этот метод.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
public function prepareColumns(): array
```

## Возвращаемое значение

Метод возвращает массив объектов `Bitrix\Main\Grid\Column\Column`, ключи — номера от нуля. Массив содержит все колонки из [getColumns](get-columns.md), в том числе скрытые.

## Особенности

Переопределите метод, чтобы изменить порядок колонок при выводе. Список полей для запроса не изменится — его возвращает метод [getOrmSelect](get-orm-select.md).

## Примеры

**Пример.** Наследник возвращает колонки в обратном порядке:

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

    public function prepareColumns(): array
    {
        return array_reverse(parent::prepareColumns());
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));

foreach ($grid->prepareColumns() as $column)
{
    echo $column->getId() . PHP_EOL;
}
```

Код выведет строки `QUANTITY`, `TITLE` и `ID`.

## Смотрите также

- [Grid::getColumns](get-columns.md)
- [Grid::getVisibleColumnsIds](get-visible-columns-ids.md)
