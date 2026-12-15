---
title: Получить фильтр грида Grid::getFilter
description: Метод Grid\Grid::getFilter возвращает объект фильтра грида или null, если у грида нет фильтра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getFilter` возвращает фильтр грида. Защищенный метод `createFilter` наследника создает фильтр. Грид берет из фильтра условия для запроса и передает фильтр в действия панели.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
final public function getFilter(): ?Filter
```

## Возвращаемое значение

Метод возвращает объект [Filter](../../filter/filter/index.md) или `null`, если наследник не переопределил `createFilter`. Метод финальный (`final`) — наследник не может его переопределить.

## Особенности

Грид создает фильтр при первом вызове и затем возвращает тот же объект. Если `createFilter` вернул `null`, грид не запоминает этот результат и при следующем вызове снова обращается к `createFilter`.

Грид не выводит фильтр на страницу. Подключите компонент `main.ui.filter` и передайте в него поля фильтра. Используйте для грида и фильтра один идентификатор.

## Примеры

**Пример.** Наследник создает фильтр с одним полем и идентификатором грида:

```php
<?php
use Bitrix\Main\Filter\DataProvider as FilterDataProvider;
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Filter\Settings as FilterSettings;
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitFilterProvider extends FilterDataProvider
{
    public function __construct(private FilterSettings $settings)
    {
    }

    public function getSettings()
    {
        return $this->settings;
    }

    public function prepareFields()
    {
        return [
            'TITLE' => $this->createField('TITLE', ['name' => 'Title', 'type' => 'string', 'default' => true]),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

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

    protected function createFilter(): ?Filter
    {
        $settings = new FilterSettings(['ID' => $this->getId()]);

        return new Filter($this->getId(), new DemoUnitFilterProvider($settings));
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$filter = $grid->getFilter();

echo $filter->getID() . PHP_EOL;
echo implode(', ', array_keys($filter->getFields()));
```

Код выведет `demo_units_grid` и `TITLE`.

## Смотрите также

- [Grid::getOrmFilter](get-orm-filter.md)
- [Filter\Filter](../../filter/filter/index.md)
- [Как создать свой грид](index.md#create-grid)
