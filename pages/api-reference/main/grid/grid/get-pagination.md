---
title: Получить постраничную навигацию Grid::getPagination
description: Метод Grid\Grid::getPagination возвращает объект постраничной навигации грида или null, если навигации нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getPagination` возвращает объект постраничной навигации. Защищенный метод `createPagination` наследника создает навигацию. Передайте в нее количество записей, чтобы компонент вывел страницы.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
final public function getPagination(): ?PageNavigation
```

## Возвращаемое значение

Метод возвращает объект [PageNavigation](../../ui/page-navigation/index.md) или `null`, если наследник не переопределил `createPagination`. Метод финальный (`final`) — наследник не может его переопределить.

## Особенности

Грид создает навигацию при первом вызове и затем возвращает тот же объект. Если `createPagination` вернул `null`, грид не запоминает этот результат и при следующем вызове снова обращается к `createPagination`.

Навигация получает номер страницы из запроса в методе [processRequest](process-request.md). До его вызова навигация, которую создал `PaginationFactory`, указывает на первую страницу. Метод читает номер, только если в запросе есть `grid_action=pagination`, идентификатор этого грида в `grid_id` и токен CSRF.

Если пользователь открывает страницу по прямой ссылке с номером, после `processRequest` вызовите метод навигации [initFromUri](../../ui/page-navigation/init-from-uri.md).

## Примеры

**Пример.** Наследник создает навигацию фабрикой. Код задает количество записей и выводит идентификатор, размер страницы и число страниц:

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

    protected function createPagination(): ?PageNavigation
    {
        return (new PaginationFactory($this, $this->getPaginationStorage()))->create();
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$pagination = $grid->getPagination();
$pagination->setRecordCount(45);

echo $pagination->getId() . PHP_EOL;
echo $pagination->getPageSize() . PHP_EOL;
echo $pagination->getPageCount();
```

Если пользователь не менял размер страницы, код выведет `demo_units_grid_nav`, `20` и `3`.

## Смотрите также

- [Grid::getOrmParams](get-orm-params.md)
- [PageNavigation](../../ui/page-navigation/index.md)
- [Навигация грида](index.md#pagination)
