---
title: Получить пользовательские настройки грида Grid::getOptions
description: Метод Grid\Grid::getOptions возвращает объект Grid\Options с колонками, сортировкой и размером страницы, которые выбрал пользователь.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getOptions` возвращает пользовательские настройки грида — видимые колонки, сортировку и размер страницы. Грид читает их в методах [getVisibleColumnsIds](get-visible-columns-ids.md) и [getOrmOrder](get-orm-order.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
final public function getOptions(): Options
```

## Возвращаемое значение

Метод возвращает объект [Grid\Options](../options/index.md). Грид создает его при первом вызове по идентификатору из [getId](get-id.md) и затем возвращает тот же объект. Метод финальный (`final`) — наследник не может его переопределить.

## Примеры

**Пример.** Код получает настройки и проверяет, что повторный вызов возвращает тот же объект:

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
$options = $grid->getOptions();

echo $options->getId() . PHP_EOL;
var_dump($options === $grid->getOptions());
```

Код выведет `demo_units_grid` и `bool(true)`.

## Смотрите также

- [Grid\Options](../options/index.md)
- [Grid::getSettings](get-settings.md)
