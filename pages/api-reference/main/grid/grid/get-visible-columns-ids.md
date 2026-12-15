---
title: Получить идентификаторы видимых колонок Grid::getVisibleColumnsIds
description: Метод Grid\Grid::getVisibleColumnsIds возвращает идентификаторы колонок, которые выбрал пользователь, или колонок по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getVisibleColumnsIds` возвращает идентификаторы видимых колонок. Передайте их в конструктор сборщика строк, чтобы он готовил только видимые значения.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
public function getVisibleColumnsIds(): array
```

## Возвращаемое значение

Метод возвращает массив строк с идентификаторами колонок. Если пользователь настроил колонки, массив содержит его набор. Иначе — колонки, у которых параметр `default` равен `true`.

## Особенности

Метод не сверяет набор пользователя с колонками грида. Если колонку убрали из кода, ее идентификатор может остаться в результате.

Метод читает набор пользователя родительским методом `GetVisibleColumns` класса [Grid\Options](../options/index.md). Для гостя `GetVisibleColumns` не учитывает настройки из сессии.

## Примеры

**Пример.** Параметр `default` есть только у колонки `TITLE`. Код выводит идентификаторы видимых колонок:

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

echo implode(', ', $grid->getVisibleColumnsIds());
```

Если пользователь не менял колонки, код выведет `TITLE`.

## Смотрите также

- [Grid::getOrmSelect](get-orm-select.md)
- [Grid::getColumns](get-columns.md)
- [Grid\Row\RowAssembler](../row/row-assembler/index.md)
