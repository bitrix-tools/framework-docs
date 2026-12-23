---
title: Grid\Grid — серверный объект грида
description: Абстрактный класс Bitrix\Main\Grid\Grid объединяет колонки, строки, панель, фильтр и навигацию грида и готовит данные для компонента main.ui.grid.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Grid` — серверная часть грида `main.ui.grid`. Объект объединяет колонки, строки, панель действий, фильтр и постраничную навигацию и решает три задачи:

- обрабатывает запросы к действиям грида, панели и строк,
- собирает параметры для метода `getList` — поля, фильтр, сортировку, лимит и смещение,
- готовит колонки и строки для компонента.

Класс абстрактный. Создайте наследника и опишите в нем колонки. Остальные части добавьте, если они нужны гриду.

Подробнее — в разделе «Использовать серверный слой Grid» статьи [Грид main.ui.grid](../../../../ui/main-ui-grid.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает идентификатор грида | |
| [getSettings](get-settings.md) | Возвращает настройки, которые передали в конструктор | |
| [getOptions](get-options.md) | Возвращает пользовательские настройки грида | |
| [getColumns](get-columns.md) | Возвращает коллекцию колонок | |
| [getRows](get-rows.md) | Возвращает коллекцию строк | |
| [getPanel](get-panel.md) | Возвращает панель групповых действий | |
| [getFilter](get-filter.md) | Возвращает фильтр грида | |
| [getPagination](get-pagination.md) | Возвращает постраничную навигацию | |
| [processRequest](process-request.md) | Обрабатывает запрос к действиям грида, панели и строк | |
| [getOrmParams](get-orm-params.md) | Возвращает параметры для `getList` | |
| [getOrmSelect](get-orm-select.md) | Возвращает список полей для запроса | |
| [getOrmFilter](get-orm-filter.md) | Возвращает условия фильтра для запроса | |
| [getOrmOrder](get-orm-order.md) | Возвращает сортировку для запроса | |
| [getVisibleColumnsIds](get-visible-columns-ids.md) | Возвращает идентификаторы видимых колонок | |
| [setRawRows](set-raw-rows.md) | Задает исходные данные строк | |
| [prepareRows](prepare-rows.md) | Возвращает строки, готовые к выводу | |
| [prepareColumns](prepare-columns.md) | Возвращает колонки для вывода | |

Метод `initPagination` и защищенный метод `getPageSizes` устарели. Вместо них переопределите в наследнике метод `createPagination`.

## Как создать свой грид {#create-grid}

Конструктор `__construct(Settings $settings)` принимает [настройки грида](../settings/index.md). Если наследник объявляет свой конструктор, вызовите в нем родительский.

Наследник обязан реализовать один метод — `createColumns(): Columns`. Он возвращает [коллекцию колонок](../column/columns/index.md).

Остальные защищенные методы переопределите при необходимости.

| Метод | Что возвращает | Если не переопределить |
| --- | --- | --- |
| `createRows(): Rows` | [Коллекцию строк](../row/rows/index.md) со сборщиком строк и провайдерами действий | Грид выводит строки без подготовки значений и без действий |
| `createPanel(): ?Panel` | Панель групповых действий [Panel](../panel/panel/index.md) | `null`, панели нет |
| `createFilter(): ?Filter` | [Фильтр](../../filter/filter/index.md) грида | `null`, фильтра нет |
| `createPagination(): ?PageNavigation` | [Постраничную навигацию](../../ui/page-navigation/index.md) | `null`, грид выводит все строки на одной странице |
| `getDefaultSorting(): array` | Сортировку, которая действует, пока пользователь не выбрал свою. Укажите ее в ключе `sort`, например `['sort' => ['TITLE' => 'ASC']]` | `['ID' => 'ASC']`. В массиве нет ключа `sort`, поэтому запрос остается без сортировки |
| `getActions(): array` | [Действия самого грида](../action/action/index.md). К своим действиям добавьте результат `parent::getActions()` | Действие перехода по страницам, если у грида есть навигация |
| `createStorage(): ?PageNavigationStorage` | [Хранилище номера страницы](../pagination/page-navigation-storage/index.md) | Хранилище в сессии |
| `processGridActionsRequest(GridRequest $request): ?GridResponse` | Ответ на действие самого грида или `null` | Метод проверяет токен CSRF и параметр `grid_id`, затем запускает действие из `grid_action` |

{% note warning "" %}

Базовый метод `createRows` не экранирует HTML в данных. Если в строках есть текст от пользователей, верните из `createRows` коллекцию со сборщиком строк, в который входит экранирующий сборщик колонок, например `Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler`.

{% endnote %}

Внутри наследника доступны методы, которые нельзя переопределить:

- `getRawRows(): array` — возвращает исходные данные, которые задал [setRawRows](set-raw-rows.md),
- `getActionById(string $id): ?Action` — находит действие грида по идентификатору,
- `getPaginationStorage(): ?PageNavigationStorage` — возвращает [хранилище номера страницы](../pagination/page-navigation-storage/index.md).

### Навигация {#pagination}

Класс `Bitrix\Main\Grid\Pagination\PaginationFactory` создает объект навигации. Он берет размер страницы из настроек пользователя и задает первую страницу. Для гостя фабрика не учитывает настройки из сессии.

Когда пользователь переходит на другую страницу, компонент отправляет запрос с параметром `grid_action=pagination`. Если номер страницы в запросе отличается от текущего, действие навигации меняет его и сохраняет в хранилище.

Фабрика принимает хранилище в конструкторе, но не читает из него номер страницы. Чтобы восстановить сохраненную страницу, вызовите в `createPagination` метод `fill` хранилища и передайте в него объект навигации.

## Как вывести грид {#show-grid}

Выполните шаги в таком порядке:

1. Создайте объект грида.
2. Вызовите [processRequest](process-request.md). Действия могут изменить данные, поэтому выбирайте строки после них.
3. Если у грида есть навигация, передайте в нее количество записей методом [setRecordCount](../../ui/page-navigation/set-record-count.md).
4. Выберите данные с параметрами [getOrmParams](get-orm-params.md) и передайте их в [setRawRows](set-raw-rows.md).
5. Подключите компонент `main.ui.grid` с параметрами из [ComponentParams::get](../component/component-params/get.md).

**Пример.** Код страницы выполняет все шаги. Класс `DemoUnitTable` — ORM-класс с данными грида:

```php
use Bitrix\Main\Grid\Component\ComponentParams;
use Bitrix\Main\Grid\Settings;

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->processRequest();

$grid->getPagination()->setRecordCount(
    DemoUnitTable::getCount($grid->getOrmFilter() ?? [])
);
$grid->setRawRows(
    DemoUnitTable::getList($grid->getOrmParams())
);

$APPLICATION->IncludeComponent(
    'bitrix:main.ui.grid',
    '',
    ComponentParams::get($grid, ['SHOW_TOTAL_COUNTER' => false])
);
```

Метод `ComponentParams::get` принимает грид и массив дополнительных параметров компонента. Дополнительные параметры заменяют те, которые метод собрал из грида.

Если ваш компонент выводит грид, унаследуйте его от [`Bitrix\Main\Grid\Component\GridComponent`](../component/grid-component/index.md). Этот класс выполняет шаги со второго по четвертый. Наследник создает грид в методе `createGrid`, передает данные в методе `fillRows` и задает количество записей в методе `fillPagination`.

## Наследники

Абстрактный класс [`Bitrix\Main\Grid\TabletGrid`](../tablet-grid/index.md) создает колонки по скалярным полям ORM-класса. Его наследник реализует метод `getTabletClass(): string`, который возвращает имя ORM-класса.

Модули наследуют `Grid` для своих списков, например `Bitrix\Catalog\Grid\ProductGrid` и `Bitrix\Intranet\User\Grid\UserGrid`.

## Примеры

**Пример.** Наследник описывает три колонки, экранирует названия и выводит по 20 строк на странице. Код передает в грид данные из массива и собирает параметры компонента:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Component\ComponentParams;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Pagination\PaginationFactory;
use Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler;
use Bitrix\Main\Grid\Row\Assembler\OnlyFieldsRowAssembler;
use Bitrix\Main\Grid\Row\Rows;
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

    protected function createRows(): Rows
    {
        return new Rows(
            new OnlyFieldsRowAssembler(
                $this->getVisibleColumnsIds(),
                new StringFieldAssembler(['TITLE'])
            )
        );
    }

    protected function createPagination(): ?PageNavigation
    {
        return (new PaginationFactory($this, $this->getPaginationStorage()))->create();
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->getPagination()->setRecordCount(2);
$grid->setRawRows([
    ['ID' => 1, 'TITLE' => 'North & West', 'QUANTITY' => 5],
    ['ID' => 2, 'TITLE' => 'South', 'QUANTITY' => 8],
]);

$params = ComponentParams::get($grid);

$columnIds = [];
foreach ($params['COLUMNS'] as $column)
{
    $columnIds[] = $column->getId();
}

echo $params['GRID_ID'] . PHP_EOL;
echo implode(', ', $columnIds) . PHP_EOL;
echo $params['ROWS'][0]['columns']['TITLE'] . PHP_EOL;
echo $params['TOTAL_ROWS_COUNT'];
```

Код выведет строки:

```text
demo_units_grid
ID, TITLE, QUANTITY
North &amp; West
2
```

## Смотрите также

- [Grid\Settings](../settings/index.md)
- [Grid\Options](../options/index.md)
- [Grid\Column\Columns](../column/columns/index.md)
- [Grid\Row\Rows](../row/rows/index.md)
- [Filter\Filter](../../filter/filter/index.md)
- [Грид main.ui.grid](../../../../ui/main-ui-grid.md)
