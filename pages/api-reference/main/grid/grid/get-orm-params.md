---
title: Получить параметры для getList Grid::getOrmParams
description: Метод Grid\Grid::getOrmParams собирает поля, сортировку, фильтр, лимит и смещение грида в массив для метода getList.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getOrmParams` собирает параметры запроса в массив для метода `getList` ORM-класса. Сначала вызовите метод [processRequest](process-request.md), чтобы навигация получила номер страницы.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
public function getOrmParams(): array
```

## Возвращаемое значение

#|
|| Ключ | Описание ||
|| select<br>`array` | Содержит список полей из [getOrmSelect](get-orm-select.md) ||
|| order<br>`array` | Содержит сортировку из [getOrmOrder](get-orm-order.md) ||
|| filter<br>`array` | Содержит условия из [getOrmFilter](get-orm-filter.md). Ключа нет, если `getOrmFilter` вернул `null` ||
|| limit<br>`int` | Содержит размер страницы. Ключа нет, если у грида нет навигации ||
|| offset<br>`int` | Содержит смещение первой записи страницы. Ключа нет, если у грида нет навигации ||
|#

## Примеры

**Пример.** Наследник задает сортировку и навигацию. Код выводит параметры для второй страницы:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Pagination\PaginationFactory;
use Bitrix\Main\Grid\Settings;
use Bitrix\Main\UI\PageNavigation;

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

    protected function createPagination(): ?PageNavigation
    {
        return (new PaginationFactory($this, $this->getPaginationStorage()))->create();
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->getPagination()->setCurrentPage(2);

echo json_encode($grid->getOrmParams());
```

Если пользователь не менял настройки грида, код выведет `{"select":["ID","TITLE"],"order":{"TITLE":"ASC"},"limit":20,"offset":20}`.

## Смотрите также

- [Grid::setRawRows](set-raw-rows.md)
- [Grid::getPagination](get-pagination.md)
- [Как вывести грид](index.md#show-grid)
