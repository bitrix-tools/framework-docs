---
title: Grid\Component\ComponentParams — параметры компонента грида
description: Финальный класс Bitrix\Main\Grid\Component\ComponentParams собирает из объекта Grid параметры для компонента main.ui.grid.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Component`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ComponentParams` связывает серверный объект грида [Grid](../../grid/index.md) с компонентом `main.ui.grid`. Класс берет у грида идентификатор, строки, колонки, навигацию и панель действий и возвращает массив параметров для `$APPLICATION->IncludeComponent`.

Обычно достаточно статического метода [get](get.md). Конструктор и метод [getParams](get-params.md) делают то же самое в два шага.

Если грид выводят без объекта `Grid`, класс не нужен. В этом случае параметры компонента передают массивом, как в статье [Грид main.ui.grid](../../../../../ui/main-ui-grid.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект для грида | |
| [get](get.md) | Возвращает параметры компонента для грида | |
| [getParams](get-params.md) | Возвращает параметры компонента для грида, который передали в конструктор | |

Класс финальный (`final`) — наследовать его нельзя. Чтобы изменить параметры, передайте свои значения в аргументе `additionParams` методов `get` и `getParams`.

## Примеры

**Пример.** Код собирает параметры компонента для грида с двумя колонками без навигации и панели действий и выводит часть из них:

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
            'TITLE' => ['name' => 'Title', 'default' => true],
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
$grid->setRawRows([
    ['ID' => 1, 'TITLE' => 'North'],
    ['ID' => 2, 'TITLE' => 'South'],
]);

$params = ComponentParams::get($grid);

echo $params['GRID_ID'] . PHP_EOL;
echo $params['TOTAL_ROWS_COUNT'] . PHP_EOL;
echo var_export($params['SHOW_PAGINATION'], true) . PHP_EOL;
echo var_export($params['SHOW_ACTION_PANEL'], true);
```

Код выведет строки:

```text
demo_units_grid
2
false
false
```

На странице передайте массив `$params` третьим аргументом в `$APPLICATION->IncludeComponent('bitrix:main.ui.grid', '', $params)`.

## Смотрите также

- [Grid\Grid](../../grid/index.md)
- [Grid::prepareRows](../../grid/prepare-rows.md)
- [Grid::prepareColumns](../../grid/prepare-columns.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
