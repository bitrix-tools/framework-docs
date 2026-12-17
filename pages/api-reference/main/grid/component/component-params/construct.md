---
title: Создать объект параметров ComponentParams::__construct
description: Конструктор Grid\Component\ComponentParams создает объект, который собирает параметры компонента main.ui.grid для грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ComponentParams::__construct` создает объект для грида. Метод [getParams](get-params.md) объекта возвращает параметры компонента. Если объект нужен только для одного вызова, используйте статический метод [get](get.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Component\ComponentParams`:

```php
public function __construct(Grid $grid)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| grid\* | [`Bitrix\Main\Grid\Grid`](../../grid/index.md) | Задает грид, из которого объект берет строки, колонки, навигацию и панель действий |

## Особенности

Конструктор только запоминает грид. Объект берет у грида строки, колонки и навигацию при вызове `getParams`, поэтому данные можно передать в грид и после создания объекта.

## Примеры

**Пример.** Код создает объект до того, как передать строки в грид. Метод `getParams` получает строки, которые есть в гриде на момент вызова:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Component\ComponentParams;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => ['name' => 'ID', 'default' => true],
        ]);
    }
}

final class DemoUnitGrid extends Grid
{
    protected function createColumns(): Columns
    {
        return new Columns(new DemoUnitColumnsProvider());
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$componentParams = new ComponentParams($grid);

$grid->setRawRows([['ID' => 1]]);
echo count($componentParams->getParams()['ROWS']) . PHP_EOL;

$grid->setRawRows([['ID' => 1], ['ID' => 2], ['ID' => 3]]);
echo count($componentParams->getParams()['ROWS']);
```

Код выведет строки `1` и `3`.

## Смотрите также

- [ComponentParams::getParams](get-params.md)
- [ComponentParams::get](get.md)
