---
title: Получить коллекцию строк Grid::getRows
description: Метод Grid\Grid::getRows возвращает коллекцию Rows, которая готовит строки грида и обрабатывает их действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getRows` возвращает коллекцию строк. Она не хранит данные, а готовит их к выводу и обрабатывает действия строк. Метод [prepareRows](prepare-rows.md) возвращает готовые строки.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
final public function getRows(): Rows
```

## Возвращаемое значение

Метод возвращает объект [Grid\Row\Rows](../row/rows/index.md). Грид создает его защищенным методом `createRows` при первом вызове и затем возвращает тот же объект. Метод финальный (`final`) — наследник не может его переопределить.

## Особенности

Базовый метод `createRows` создает коллекцию без провайдеров действий и со сборщиком `EmptyRowAssembler`, который не меняет значения.

Сборщик строк получает видимые колонки, когда грид создает коллекцию. Если пользовательские настройки изменились позже, сборщик их не учтет.

## Примеры

**Пример.** Грид экранирует названия. Код готовит одну строку через коллекцию:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler;
use Bitrix\Main\Grid\Row\Assembler\OnlyFieldsRowAssembler;
use Bitrix\Main\Grid\Row\Rows;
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

    protected function createRows(): Rows
    {
        return new Rows(
            new OnlyFieldsRowAssembler(
                $this->getVisibleColumnsIds(),
                new StringFieldAssembler(['TITLE'])
            )
        );
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$rows = $grid->getRows()->prepareRows([
    ['ID' => 1, 'TITLE' => 'North & West'],
]);

echo $rows[0]['columns']['TITLE'];
```

Код выведет `North &amp; West`.

## Смотрите также

- [Grid::prepareRows](prepare-rows.md)
- [Grid\Row\Rows](../row/rows/index.md)
- [Как создать свой грид](index.md#create-grid)
