---
title: Получить сортировку для запроса Grid::getOrmOrder
description: Метод Grid\Grid::getOrmOrder возвращает сортировку, которую выбрал пользователь, или сортировку по умолчанию для параметра order метода getList.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getOrmOrder` возвращает сортировку для параметра `order` метода `getList`. Метод берет последнюю сортировку, которую пользователь выбрал в гриде. Если пользователь не выбирал сортировку, метод берет значение по умолчанию.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
public function getOrmOrder(): array
```

## Возвращаемое значение

Метод возвращает массив, где ключ — поле, значение — направление сортировки. Если пользователь не выбирал сортировку и в сортировке по умолчанию нет ключа `sort`, метод возвращает пустой массив.

## Особенности

Защищенный метод `getDefaultSorting` возвращает сортировку по умолчанию. Переопределите его и укажите сортировку в ключе `sort`.

{% note warning "" %}

Базовый метод `getDefaultSorting` возвращает `['ID' => 'ASC']` без ключа `sort`. Метод [Options::getSorting](../options/get-sorting.md) не учитывает такой массив, и запрос остается без сортировки.

{% endnote %}

Метод не проверяет, есть ли в гриде колонка с таким полем. Если набор колонок меняется, переопределите метод и оставьте только известные поля.

## Примеры

**Пример.** Наследник задает сортировку по названию:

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

    protected function getDefaultSorting(): array
    {
        return ['sort' => ['TITLE' => 'ASC']];
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));

echo json_encode($grid->getOrmOrder());
```

Если пользователь не менял сортировку, код выведет `{"TITLE":"ASC"}`.

## Смотрите также

- [Grid::getOrmParams](get-orm-params.md)
- [Options::getSorting](../options/get-sorting.md)
- [Как создать свой грид](index.md#create-grid)
