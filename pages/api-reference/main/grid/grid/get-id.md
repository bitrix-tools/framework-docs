---
title: Получить идентификатор грида Grid::getId
description: Метод Grid\Grid::getId возвращает идентификатор грида из объекта настроек.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getId` возвращает идентификатор грида. Передайте его в параметр `GRID_ID` компонента `main.ui.grid`, если собираете параметры без [ComponentParams](../component/component-params/index.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
final public function getId(): string
```

## Возвращаемое значение

Метод возвращает непустую строку — результат [Settings::getID](../settings/get-id.md). Метод финальный (`final`) — наследник не может его переопределить.

## Примеры

**Пример.** Код создает грид и выводит его идентификатор:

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

echo $grid->getId();
```

Код выведет `demo_units_grid`.

## Смотрите также

- [Grid::getSettings](get-settings.md)
- [Settings::getID](../settings/get-id.md)
