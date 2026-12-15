---
title: Получить условия фильтра Grid::getOrmFilter
description: Метод Grid\Grid::getOrmFilter возвращает условия из фильтра грида для параметра filter метода getList или null, если фильтра нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getOrmFilter` возвращает условия для параметра `filter` метода `getList`. Пользователь задает их в фильтре грида. По этим же условиям считайте количество записей для навигации.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
public function getOrmFilter(): ?array
```

## Возвращаемое значение

Метод возвращает результат [Filter::getValue](../../filter/filter/get-value.md) — массив условий. Если пользователь не задал условия, массив пустой. Если у грида нет фильтра, метод возвращает `null`.

## Особенности

Метод `getValue` находит значения пользователя по идентификатору из настроек провайдера фильтра. Этот идентификатор должен совпадать с параметром `FILTER_ID` компонента `main.ui.filter`.

Чтобы добавить постоянное условие, например ограничение по правам, переопределите метод.

## Примеры

**Пример.** Наследник добавляет к условиям пользователя постоянное условие по полю `ACTIVE`:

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

    public function getOrmFilter(): ?array
    {
        $filter = parent::getOrmFilter() ?? [];
        $filter['=ACTIVE'] = 'Y';

        return $filter;
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));

echo json_encode($grid->getOrmFilter());
```

Если пользователь не задал условия в фильтре, код выведет `{"=ACTIVE":"Y"}`.

## Смотрите также

- [Grid::getFilter](get-filter.md)
- [Grid::getOrmParams](get-orm-params.md)
- [Filter::getValue](../../filter/filter/get-value.md)
