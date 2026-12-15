---
title: Получить поля для запроса Grid::getOrmSelect
description: Метод Grid\Grid::getOrmSelect возвращает поля видимых и обязательных колонок грида для параметра select метода getList.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getOrmSelect` возвращает список полей для параметра `select` метода `getList`. Список содержит поля видимых колонок и колонок с параметром `necessary`.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
public function getOrmSelect(): array
```

## Возвращаемое значение

Метод возвращает массив имен полей. Метод `getSelect` коллекции [Columns](../column/columns/index.md) собирает его по идентификаторам из [getVisibleColumnsIds](get-visible-columns-ids.md).

## Особенности

Если поле нужно действию строки или сборщику, а его колонка может быть скрыта, задайте колонке параметр `necessary`. Если для поля нет колонки, переопределите метод и добавьте поле к результату родительского метода.

## Примеры

**Пример.** Колонка `ID` скрыта, но у нее задан параметр `necessary`. Код выводит поля для запроса:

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

echo implode(', ', $grid->getOrmSelect());
```

Если пользователь не менял колонки, код выведет `ID, TITLE`. Колонка `QUANTITY` скрыта, поэтому ее поля в списке нет.

## Смотрите также

- [Grid::getOrmParams](get-orm-params.md)
- [Grid\Column\Columns](../column/columns/index.md)
