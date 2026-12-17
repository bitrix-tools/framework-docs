---
title: Серверный источник данных ui.data-grid
description: 'Серверный источник данных ui.data-grid. UI Bitrix Framework: контроллер GridController, интерфейс DataSource, колонки Schema и Field, строки Row, запрос Query и страница Page, фильтр страницы, правка ячеек, создание строк, группы, дерево, групповые действия, перенос строк, пользовательские поля и коды ошибок.'
---

Серверный источник данных отдает строки [таблицы `ui.data-grid`](./index.md), которая работает через [`ControllerDataSource`](./index.md#controller-data-source) — JS-источник строк таблицы, который обращается к контроллеру модуля. Источник описывает колонки, читает данные с учетом сортировки, фильтра и прав пользователя, сохраняет изменения из таблицы.

Серверная часть состоит из двух классов модуля:

- источник данных — класс, который реализует интерфейс `Bitrix\UI\DataGrid\DataSource` и дополнительные интерфейсы для правки, создания, групп и других возможностей,
- контроллер — наследник `Bitrix\UI\DataGrid\Controller\GridController`. Он принимает запросы таблицы и передает их источнику.

Все классы находятся в модуле `ui`. Подключите модуль через `Loader::requireModule('ui')` до обращения к классам.

## Возможности источника

Обязательный интерфейс `DataSource` отдает колонки и страницы строк. Остальные возможности источник объявляет дополнительными интерфейсами. Если интерфейса нет, контроллер отвечает на запрос таблицы ошибкой `ACTION_NOT_SUPPORTED`. Исключение — правка ячеек. Без `EditableDataSource` контроллер отвечает ошибкой `FIELD_NOT_EDITABLE`.

| Интерфейс | Что дает таблице | Действие контроллера |
|---|---|---|
| `DataSource` | Колонки и страницы строк | `schema`, `list` |
| `RowDataSource` | Одна строка по идентификатору, например для обновления строки после изменения вне таблицы | `row` |
| `EditableDataSource` | Правка значений в ячейках | `update` |
| `CreatableDataSource` | Быстрое добавление строк | `create` |
| `GroupedDataSource` | Группы строк по значению колонки | `groups` |
| `GroupActionDataSource` | Групповые действия над выбранными строками | `groupAction` |
| `CellActionDataSource` | Действия в ячейках и быстрые действия колонки | `cellAction` |
| `MovableDataSource` | Перенос строк перетаскиванием | `move` |
| `MovableGroupsDataSource` | Перенос групп перетаскиванием | `moveGroup` |
| `QueryAwareDataSource` | Колонки и параметры страницы в методах без `Query` — для строки, правки, создания, действий и переноса | — |
| `SchemaLookupDataSource` | Поиск колонки и группового действия без построения всей схемы | — |

В примерах статьи источник `Vendor\Example\DataGrid\OrdersDataSource` модуля `vendor.example` отдает заказы из ORM-класса `Vendor\Example\Model\OrderTable` с полями `ID`, `TITLE`, `STATUS` и `CREATED`. Поле `STATUS` обязательное и по умолчанию равно `new`, поэтому у каждого заказа есть статус. Класс лежит в файле `/local/modules/vendor.example/lib/DataGrid/OrdersDataSource.php` и объявляет интерфейсы возможностей, которые нужны таблице. Методы из разделов ниже — методы этого класса.

Таблице только для чтения достаточно интерфейса `DataSource` и двух методов — `getSchema()` и `fetch()`. Остальные интерфейсы добавляйте по нужным возможностям.

**Пример.** Объявление класса источника заказов. Все дополнительные интерфейсы расширяют `DataSource`, поэтому отдельно его не объявляют.

```php
<?php

namespace Vendor\Example\DataGrid;

use Bitrix\UI\DataGrid\CreatableDataSource;
use Bitrix\UI\DataGrid\EditableDataSource;
use Bitrix\UI\DataGrid\GroupActionDataSource;
use Bitrix\UI\DataGrid\GroupedDataSource;
use Bitrix\UI\DataGrid\RowDataSource;

final class OrdersDataSource implements
    EditableDataSource,
    RowDataSource,
    CreatableDataSource,
    GroupedDataSource,
    GroupActionDataSource
{
    // getSchema(), fetch() и методы интерфейсов из разделов ниже
}
```

Для переноса строк и действий в ячейках добавьте в список интерфейсы `MovableDataSource` и `CellActionDataSource`. Они описаны в разделах [Сохранить порядок строк и групп](#move) и [Выполнить действие в ячейке](#cell-action).

## Описать колонки {#schema}

Метод `getSchema()` возвращает объект `Schema` с колонками таблицы. Каждую колонку описывает объект `Field`. Конструктор `Field` принимает много необязательных параметров, поэтому передавайте их по именам.

**Пример.** Колонки таблицы заказов. Название нельзя скрыть, у заголовка есть подсказка.

```php
use Bitrix\UI\DataGrid\CellType;
use Bitrix\UI\DataGrid\EnumOption;
use Bitrix\UI\DataGrid\Field;
use Bitrix\UI\DataGrid\LabelStyle;
use Bitrix\UI\DataGrid\Schema;

public function getSchema(): Schema
{
    return new Schema(
        new Field('ID', 'ID', CellType::Number, sortable: true, width: 80),
        new Field('TITLE', 'Название', CellType::Title, sortable: true, editable: true, hint: 'Название заказа', locked: true),
        new Field('STATUS', 'Статус', CellType::Enum, editable: true, groupable: true, options: [
            new EnumOption('new', 'Новый'),
            new EnumOption('work', 'В работе', LabelStyle::TintedWarning),
            new EnumOption('done', 'Выполнен', LabelStyle::TintedSuccess),
        ]),
        new Field('CREATED', 'Создан', CellType::Date, sortable: true),
    );
}
```

Если две колонки получили одинаковый `id`, в схеме остается последняя.

В таблице — параметры `Field`, от которых зависит работа источника. Параметры вида колонки — ширина, скрытие, подсказка, запрет скрытия — и параметры для отдельных типов описаны в разделе [Задать параметры колонки](./cells.md#column-params). Типы ячеек `CellType` и формат значений — в разделе [Выбрать тип ячейки](./cells.md#cell-types).

*Обязательные параметры обозначены \*.*

| Параметр | Тип | Описание |
|---|---|---|
| `id`\* | `string` | Идентификатор колонки. По нему строки передают значения, а таблица хранит настройки пользователя |
| `title`\* | `string` | Заголовок колонки |
| `type`\* | `CellType` | Тип ячейки |
| `sortable` | `bool` | `true` разрешает сортировку по колонке. Таблица запрашивает сортировку только по таким колонкам. По умолчанию `false` |
| `editable` | `bool` | `true` разрешает правку ячеек колонки. Действует, только если тип ячейки поддерживает правку и колонка не множественная. По умолчанию `false` |
| `options` | `EnumOption[]` | Варианты значений для колонок `enum` и `stage` |
| `multiple` | `bool` | `true` — ячейка содержит список значений. Множественную колонку нельзя редактировать. По умолчанию `false` |
| `groupable` | `bool` | `true` разрешает группировку строк по колонке. По умолчанию `false` |
| `emptyGroupTitle` | `?string` | Заголовок группы строк без значения, например «Без статуса» |

Групповые действия добавляет в схему метод `withGroupActions()`. Он описан в разделе [Выполнить групповые действия](#group-actions).

Колонки можно вывести вместе со страницей, чтобы таблица не запрашивала их отдельно. Как это сделать, описано в разделе [Вывести колонки и настройки вместе со страницей](./index.md#page-schema-settings).

Контроллер ищет в схеме колонку и групповое действие из каждого запроса — например колонку сортировки или измененную колонку. Если схема строится долго, например читает пользовательские поля, реализуйте интерфейс `SchemaLookupDataSource`. Его методы `getField(string $id): ?Field` и `getGroupAction(string $id): ?GroupAction` находят одну колонку и одно действие без построения всей схемы. Они должны возвращать те же объекты, что и `getSchema()`. Всю схему контроллер строит только для запроса колонок.

## Отдать страницу строк {#fetch}

Метод `fetch(Query $query): Page` получает запрос таблицы и возвращает страницу строк. Значения фильтра страницы в запросе нет. Источник читает их сам, как описано в разделе [Применить фильтр страницы](#filter).

Права пользователя на строки списка проверяйте в `fetch()` так же, как в `fetchRow()`. Условие прав входит в фильтр выборки. Иначе список покажет записи, которые пользователь не может открыть.

| Свойство `Query` | Тип | Описание |
|---|---|---|
| `page` | `int` | Номер страницы, начиная с 1 |
| `pageSize` | `int` | Число строк на странице, от 1 до 100. В запросе групп — до 500 групп. Запрос с большим размером контроллер отклоняет ошибкой `INVALID_QUERY` |
| `sort` | `?Sort` | Сортировка. `fieldId` — колонка, `direction` — `SortDirection::Asc` или `SortDirection::Desc`. `null` — пользователь не выбрал сортировку |
| `columns` | `?array` | Колонки, которые видит пользователь. Источник может не заполнять значения остальных колонок. `null` — все колонки. Метод `hasColumn($id)` возвращает `true`, если колонку видно или `columns` равен `null` |
| `params` | `array` | Параметры страницы из `ControllerDataSource`. Подробнее — в разделе [Передать параметры страницы](#params) |
| `withTotal` | `bool` | `true` — таблице нужно общее число строк |
| `grouping` | `?Sort` | Колонка группировки и порядок групп. `null` — строки без групп |
| `group` | `?string` | Ключ группы, строки которой запрашивает таблица. `''` — группа строк без значения, `null` — запрос не по группе |
| `tree` | `bool` | `true` — таблица выводит строки деревом |
| `parentId` | `int`, `string` или `null` | Строка, дочерние строки которой запрашивает таблица. `null` — строки верхнего уровня |

Метод `getOffset()` возвращает смещение первой строки страницы, метод `getFetchLimit()` — размер страницы плюс одна строка. По лишней строке метод `Page::fromRows()` определяет, есть ли следующая страница.

Метод `Page::fromRows($items, $query, $totalCount, $buildRows)` собирает страницу из прочитанных элементов. Если элементов больше `pageSize`, метод отбрасывает лишний и отмечает, что есть следующая страница. Функция `$buildRows` получает элементы страницы и возвращает объекты `Row` только для них. Общее число строк передавайте, если `$query->withTotal` равен `true`.

**Пример.** Источник читает страницу заказов из ORM с сортировкой из запроса. Без сортировки заказы идут от новых к старым. Метод `getOrmFilter()` описан в разделе [Применить фильтр страницы](#filter), метод `toRow()` — в разделе [Описать строку](#row).

```php
use Bitrix\UI\DataGrid\Page;
use Bitrix\UI\DataGrid\Query;
use Vendor\Example\Model\OrderTable;

public function fetch(Query $query): Page
{
    $order = $query->sort !== null
        ? [$query->sort->fieldId => $query->sort->direction->value]
        : ['ID' => 'desc'];

    $result = OrderTable::getList([
        'filter' => $this->getOrmFilter(),
        'order' => $order,
        'offset' => $query->getOffset(),
        'limit' => $query->getFetchLimit(),
        'count_total' => $query->withTotal,
    ]);
    $items = $result->fetchAll();
    $total = $query->withTotal ? $result->getCount() : null;

    return Page::fromRows(
        $items,
        $query,
        $total,
        fn(array $items) => array_map($this->toRow(...), $items),
    );
}
```

Если порядок строк без сортировки совпадает с одной из сортируемых колонок, передайте его таблице в параметре `defaultSort`. Параметр описан в статье [Таблица ui.data-grid](./index.md#default-sort).

### Описать строку {#row}

Строку описывает объект `Row`. Конструктор принимает идентификатор и массив значений по `id` колонок. Значения сложных ячеек создают фабричные методы класса `Bitrix\UI\DataGrid\Value`, например `Value::title()`, `Value::enum()`, `Value::date()`. Методы описаны в разделе [Выбрать тип ячейки](./cells.md#cell-types).

**Пример.** Метод `toRow()` превращает запись заказа в строку таблицы. Выполненный заказ выглядит выключенным и не выбирается флажком. В `meta` строка передает признак, по которому меню строки покажет пункт удаления.

```php
use Bitrix\UI\DataGrid\Row;
use Bitrix\UI\DataGrid\Value;

private function toRow(array $item): Row
{
    $status = $this->getSchema()->getField('STATUS')->getOption($item['STATUS']);

    return new Row(
        (int)$item['ID'],
        [
            'ID' => (int)$item['ID'],
            'TITLE' => Value::title($item['TITLE']),
            'STATUS' => $status ? Value::enum($status) : null,
            'CREATED' => Value::date($item['CREATED']),
        ],
        editable: true,
        muted: $item['STATUS'] === 'done',
        selectable: $item['STATUS'] !== 'done',
        meta: ['canDelete' => $item['STATUS'] === 'new'],
    );
}
```

Метод схемы `getField($id)` возвращает колонку `Field` или `null`, метод колонки `getOption($id)` — вариант `EnumOption` или `null`. В примере схема строится быстро, поэтому `toRow()` берет колонку статуса из `getSchema()`. Если схема дорогая, получите колонку один раз и сохраните ее в свойстве источника.

| Параметр `Row` | Тип | Описание |
|---|---|---|
| `id`\* | `int` или `string` | Идентификатор строки |
| `values`\* | `array` | Значения ячеек по `id` колонок |
| `editable` | `bool` | `true` разрешает правку ячеек строки в редактируемых колонках. По умолчанию `false` |
| `editableCells` | `array` | Ячейки строки только для чтения. Ключ — `id` колонки, значение — `false` |
| `options` | `array` | Варианты значений, которые редактор ячейки предлагает в этой строке. Ключ — `id` колонки, значение — массив `id` вариантов |
| `counters` | `array` | Счетчики в ячейках по `id` колонок |
| `actions` | `array` | Действия в ячейках по `id` колонок |
| `quickActions` | `array` | Быстрые действия колонок, которых нет в строке. Ключ — `id` колонки, значение — `false` |
| `childCount` | `?int` | Число дочерних строк в дереве |
| `muted` | `bool` | `true` показывает строку приглушенной, например отключенную запись. Строка работает как обычная. По умолчанию `false` |
| `selectable` | `bool` | `false` убирает у строки флажок выбора, например когда пользователь не может ее менять. По умолчанию `true` |
| `meta` | `array` | Данные строки без колонки, например права для [пунктов меню строки](./js.md#row-actions). Данные уходят в браузер с каждой строкой, поэтому передавайте небольшие значения без секретов |

Ячейки только для чтения и варианты строки — подсказка для интерфейса. Источник все равно проверяет право на изменение в методах правки.

Строка с `selectable: false` не попадает в выбор кликом и выбор страницы. Если пользователь выбрал все строки или целые группы, групповое действие получает фильтр, а не идентификаторы. Такие строки источник исключает из выборки сам, как в примере раздела [Выполнить групповые действия](#group-actions).

Методы `with...` возвращают копию строки с изменением:

- `withReadOnlyCell($columnId)` — делает ячейку строки доступной только для чтения,
- `withOptions($columnId, $optionIds)` — ограничивает варианты редактора ячейки,
- `withoutQuickAction($columnId)` — убирает быстрое действие колонки,
- `withChildCount($count)` — задает число дочерних строк,
- `withMuted($muted)` — приглушает строку,
- `withoutSelection()` — убирает флажок выбора,
- `withMeta($meta)` — дополняет `meta`.

## Создать контроллер {#controller}

Контроллер наследует `GridController` и возвращает источник в методе `getDataSource()`. В примере контроллер лежит в файле `/local/modules/vendor.example/lib/Controller/DataGridOrders.php`. Действия `schema`, `list`, `row`, `update` и другие уже есть в `GridController`, писать их не нужно.

**Пример.** Контроллер таблицы заказов проверяет право на модуль перед каждым действием.

```php
<?php

namespace Vendor\Example\Controller;

use Bitrix\Main\Engine\Action;
use Bitrix\Main\Error;
use Bitrix\Main\Loader;
use Bitrix\UI\DataGrid\Controller\GridController;
use Bitrix\UI\DataGrid\DataSource;
use Bitrix\UI\DataGrid\ErrorCode;
use Vendor\Example\DataGrid\OrdersDataSource;

Loader::requireModule('ui');

final class DataGridOrders extends GridController
{
    protected function getDataSource(): DataSource
    {
        return new OrdersDataSource();
    }

    protected function processBeforeAction(Action $action): bool
    {
        global $APPLICATION;

        if ($APPLICATION->GetGroupRight('vendor.example') < 'R')
        {
            $this->addError(new Error('Нет доступа к заказам', ErrorCode::ACCESS_DENIED));

            return false;
        }

        return parent::processBeforeAction($action);
    }
}
```

Зарегистрируйте пространство имен контроллеров в файле `/local/modules/vendor.example/.settings.php`. Тогда таблица обращается к контроллеру по префиксу `vendor:example.DataGridOrders`. Страница передает префикс в конструктор `ControllerDataSource`, как в разделе [Вывести строки с сервера](./index.md#controller-data-source). Регистрация и формат имен описаны в статье [Контроллеры](../../framework/controllers.md).

```php
<?php

return [
    'controllers' => [
        'value' => [
            'defaultNamespace' => '\\Vendor\\Example\\Controller',
        ],
        'readonly' => true,
    ],
];
```

Класс `GridController` не проверяет права пользователя. Проверьте их в контроллере, как в примере выше, или в методах источника. Проверка права на модуль описана в разделе [Проверить право на модуль](../../security/access-control.md#check-module-right), проверка доступа к объекту — в разделе [Проверить доступ к объекту в контроллере](../../security/access-control.md#check-in-controller).

Действия контроллера доступны только авторизованному пользователю и проверяют CSRF-токен — это [фильтры по умолчанию](../../framework/pre-post-filters.md#default-filters) для контроллеров. Действия, которые меняют данные, принимают только POST-запросы.

## Передать параметры страницы {#params}

Параметры страницы — значения, которые таблица отправляет с каждым запросом, например идентификатор документа, заказы которого выводит таблица. На странице передайте их в `params` конструктора [`ControllerDataSource`](./index.md#controller-data-source).

```js
const source = new ControllerDataSource('vendor:example.DataGridOrders', {
    params: { documentId: 15 },
});
```

Источник получает параметры в `$query->params`. Метод `$query->getParam($name)` возвращает один параметр или `null`. Контроллер принимает только скалярные значения, строки `'true'` и `'false'` превращает в `true` и `false`.

**Пример.** Источник выбирает заказы документа из параметра `documentId` в методах `fetch()` и `fetchGroups()`. В примере у заказа есть поле `DOCUMENT_ID`, а право пользователя на документ модуль проверяет до выборки.

```php
$documentId = (int)$query->getParam('documentId');
// здесь модуль проверяет право пользователя на документ $documentId

$filter = $this->getOrmFilter();
$filter['=DOCUMENT_ID'] = $documentId;
```

Остальные методы источника — `fetchRow()`, `update()`, `create()`, `runCellAction()`, `runGroupAction()`, `move()` и `moveGroup()` — не получают `Query`. Если источнику нужны параметры или колонки в этих методах, реализуйте интерфейс `QueryAwareDataSource`. Контроллер вызывает его метод `useQuery(Query $query): void` до метода источника и передает колонки, которые видит пользователь, и параметры страницы. Сохраните запрос в свойстве источника и отвечайте строкой с теми же колонками. В ответе такого источника контроллер оставляет только значения колонок из запроса. Ответ источника без `QueryAwareDataSource` контроллер не сокращает.

**Пример.** Список подзадач одной задачи. Задачу передает параметр `parentId` из `ControllerDataSource`, а число подзадач источник считает, только если колонку видно.

```php
<?php

namespace Vendor\Example\DataGrid;

use Bitrix\UI\DataGrid\CellType;
use Bitrix\UI\DataGrid\Field;
use Bitrix\UI\DataGrid\Page;
use Bitrix\UI\DataGrid\Query;
use Bitrix\UI\DataGrid\QueryAwareDataSource;
use Bitrix\UI\DataGrid\Row;
use Bitrix\UI\DataGrid\RowDataSource;
use Bitrix\UI\DataGrid\Schema;
use Bitrix\UI\DataGrid\Value;
use Vendor\Example\Model\TaskTable;

final class SubtasksDataSource implements RowDataSource, QueryAwareDataSource
{
	private ?Query $query = null;

	public function getSchema(): Schema
	{
		return new Schema(
			new Field('TITLE', 'Подзадача', CellType::Title),
			new Field('SUBTASKS', 'Подзадач', CellType::Number),
		);
	}

	public function useQuery(Query $query): void
	{
		$this->query = $query;
	}

	public function fetch(Query $query): Page
	{
		$this->query = $query;

		$items = TaskTable::getList([
			'select' => ['ID', 'TITLE'],
			'filter' => ['=PARENT_ID' => $this->getParentId()],
			'order' => ['ID' => 'asc'],
			'offset' => $query->getOffset(),
			'limit' => $query->getFetchLimit(),
		])->fetchAll();

		return Page::fromRows($items, $query, null, fn(array $items) => array_map($this->toRow(...), $items));
	}

	public function fetchRow(int|string $id): ?Row
	{
		// подзадача другой задачи в этот список не входит
		$item = TaskTable::getList([
			'select' => ['ID', 'TITLE'],
			'filter' => ['=ID' => $id, '=PARENT_ID' => $this->getParentId()],
		])->fetch();

		return $item ? $this->toRow($item) : null;
	}

	private function getParentId(): int
	{
		// здесь модуль проверяет право пользователя на задачу из параметра
		return (int)$this->query?->getParam('parentId');
	}

	private function toRow(array $item): Row
	{
		$values = ['TITLE' => Value::title($item['TITLE'])];

		// число подзадач считается отдельным запросом, только если колонку видно
		if ($this->query?->hasColumn('SUBTASKS'))
		{
			$values['SUBTASKS'] = TaskTable::getCount(['=PARENT_ID' => $item['ID']]);
		}

		return new Row((int)$item['ID'], $values);
	}
}
```

На странице источник получает параметр так:

```js
const source = new ControllerDataSource('vendor:example.DataGridSubtasks', { params: { parentId: 1 } });
```

Параметр приходит в источник строкой `'1'`, поэтому источник приводит его к числу.

Параметры приходят из браузера. Проверяйте права пользователя на объект из параметра так же, как на любые входные данные.

## Применить фильтр страницы {#filter}

Таблица не передает значения [фильтра `main.ui.filter`](../main-ui-filter.md) в запросе. Фильтр сохраняет их на сервере до того, как таблица запросит строки. Источник читает значения через `Bitrix\Main\UI\Filter\Options` с идентификатором фильтра.

Список полей фильтра нужен в двух местах — в параметре `FILTER` компонента и в методе `getFilter()`. Храните его в источнике.

**Пример.** Источник описывает поля фильтра заказов и превращает его значения в ORM-фильтр. Строка поиска ищет по названию.

```php
use Bitrix\Main\UI\Filter\Options;

public const FILTER_ID = 'orders_grid';

public static function getFilterFields(): array
{
    return [
        ['id' => 'TITLE', 'name' => 'Название', 'type' => 'string', 'default' => true],
        [
            'id' => 'STATUS',
            'name' => 'Статус',
            'type' => 'list',
            'items' => ['new' => 'Новый', 'work' => 'В работе', 'done' => 'Выполнен'],
            'params' => ['multiple' => 'Y'],
            'default' => true,
        ],
    ];
}

private function getOrmFilter(): array
{
    $values = (new Options(self::FILTER_ID))->getFilter(self::getFilterFields());

    $filter = [];
    if (!empty($values['TITLE']))
    {
        $filter[] = ['%TITLE' => $values['TITLE']];
    }
    if (!empty($values['FIND']))
    {
        $filter[] = ['%TITLE' => $values['FIND']];
    }
    if (!empty($values['STATUS']))
    {
        $filter['@STATUS'] = $values['STATUS'];
    }

    // здесь модуль добавляет в фильтр условие прав пользователя

    return $filter;
}
```

На странице выведите фильтр с теми же полями и передайте его идентификатор в `filterId` таблицы. Параметр описан в разделе [Связать с фильтром](./index.md#filter).

```php
<?php

use Vendor\Example\DataGrid\OrdersDataSource;

$APPLICATION->IncludeComponent(
    'bitrix:main.ui.filter',
    '',
    [
        'FILTER_ID' => OrdersDataSource::FILTER_ID,
        'FILTER' => OrdersDataSource::getFilterFields(),
        'ENABLE_LIVE_SEARCH' => true,
        'ENABLE_LABEL' => true,
    ]
);
```

Ключи, которые возвращает `getFilter()` для разных типов полей, описаны в разделе [Получить значения](../main-ui-filter.md#poluchit-znacheniya) статьи о фильтре.

Применяйте тот же фильтр во всех методах, которые читают список, — в `fetch()`, `fetchGroups()` и в групповых действиях над всеми строками.

## Сохранить изменения ячеек {#update}

Реализуйте интерфейс `EditableDataSource` и задайте колонке `editable: true`, а строке — `editable: true`. Другие условия, при которых таблица открывает редактор ячейки, описаны в разделе [Разрешить правку ячеек](./cells.md#editable). Метод `update(int|string $id, Field $field, mixed $value): UpdateResult` сохраняет новое значение и возвращает строку после изменения.

Контроллер проверяет значение по типу колонки до вызова `update()`. Источник получает значение в формате типа:

| Тип колонки | Значение в `$value` |
|---|---|
| `text`, `title`, `phone`, `email` | `string`. Для `title` строка не пустая |
| `number`, `percent` | `float` или `null` |
| `money` | `array` с ключами `amount` — `float` и `currency` — `string`, код валюты из списка `currencies` колонки |
| `date`, `datetime`, `deadline` | `int` — Unix-время в секундах — или `null` |
| `boolean`, `switch` | `bool` |
| `enum`, `stage` | `string` — `id` варианта из `options` колонки |
| `user` | `int` — идентификатор пользователя |

Если значение не подходит по типу, контроллер возвращает ошибку `INVALID_VALUE` и не вызывает `update()`. Если колонка не редактируется, контроллер возвращает ошибку `FIELD_NOT_EDITABLE`.

Источник проверяет права, бизнес-правила, ячейки только для чтения и варианты, недоступные строке. Чтобы отказать в изменении, добавьте ошибку в `UpdateResult`. Таблица вернет прежнее значение и покажет текст ошибки. Если значение неверно по смыслу, можно выбросить `Bitrix\UI\DataGrid\InvalidValueException` — контроллер вернет ошибку `INVALID_VALUE` с текстом исключения.

**Пример.** Источник сохраняет новое значение ячейки заказа и возвращает обновленную строку. Метод `fetchRow()` описан в разделе [Отдать одну строку](#row-source).

```php
use Bitrix\Main\Error;
use Bitrix\UI\DataGrid\Field;
use Bitrix\UI\DataGrid\UpdateResult;
use Vendor\Example\Model\OrderTable;

public function update(int|string $id, Field $field, mixed $value): UpdateResult
{
    $result = new UpdateResult();
    // здесь модуль проверяет право пользователя на изменение заказа $id

    $updateResult = OrderTable::update($id, [$field->id => $value]);
    if (!$updateResult->isSuccess())
    {
        return $result->addErrors($updateResult->getErrors());
    }

    $row = $this->fetchRow($id);

    return $row ? $result->setRow($row) : $result->addError(new Error('Заказ не найден'));
}
```

В примере редактируются колонки `TITLE` и `STATUS`, их значения подходят полям ORM без преобразования. Значения других типов приведите к типу поля сами, например Unix-время даты — к `Bitrix\Main\Type\Date`. Если `id` колонок не совпадают с полями ORM, сопоставьте их.

Успешный `UpdateResult` должен содержать строку из `setRow()`. Без строки таблица не примет ответ и сочтет изменение неудачным.

## Отдать одну строку {#row-source}

Интерфейс `RowDataSource` отдает строку по идентификатору. Метод `fetchRow(int|string $id): ?Row` возвращает `null`, если строки нет или пользователь не может ее читать. Тогда контроллер отвечает ошибкой `NOT_FOUND`.

Строку запрашивает метод таблицы `refreshRow()`, например после изменения записи в другой вкладке или по команде модуля Push and Pull. Метод описан в разделе [Обновить строки по событию](./js.md#refresh-rows).

**Пример.** Источник отдает один заказ.

```php
use Bitrix\UI\DataGrid\Row;
use Vendor\Example\Model\OrderTable;

public function fetchRow(int|string $id): ?Row
{
    // здесь модуль проверяет право пользователя на чтение заказа $id и при отказе возвращает null
    $item = OrderTable::getById($id)->fetch();

    return $item ? $this->toRow($item) : null;
}
```

Идентификатор из строки цифр без ведущих нулей контроллер передает источнику как `int`.

## Создать строку {#create}

Интерфейс `CreatableDataSource` создает строки из строки ввода — строки для быстрого добавления записи в таблице. На странице включите ее параметром таблицы `quickAdd`, он описан в разделе [Сгруппировать строки, вывести дерево, добавить и перенести строки](./index.md#grouping-tree-add-drag). Метод `create(Draft $draft): AddResult` создает запись, проверяет права и сообщает, куда попала новая строка.

Свойства `Draft`:

- `values` — `array`, значения колонок новой строки, проверенные по типу. Формат значений тот же, что в методе `update()`, он описан в разделе [Сохранить изменения ячеек](#update). Значения неизвестных колонок контроллер отбрасывает,
- `groupFieldId` и `groupKey` — `?string`, колонка группировки и ключ группы, в которую пользователь добавил строку. `null` — строка добавлена не в группу, ключ `''` — группа строк без значения,
- `parentId` — `int`, `string` или `null`, родительская строка в дереве.

Метод `AddResult::setPlacement($matchesFilter, $group, $parentId)` сообщает таблице место строки. Аргумент `$group` — ключ группы строки, `$parentId` — родительская строка, оба необязательны и по умолчанию равны `null`. Аргумент `$matchesFilter` равен `false`, если фильтр страницы не пропускает новую строку, и `null`, если источник этого не знает. Таблица покажет строку в начале ее группы, под родительской строкой или в начале списка.

**Пример.** Источник создает заказ с названием из строки ввода. В группе статуса заказ получает статус группы. Метод `fetchRow()` описан в разделе [Отдать одну строку](#row-source).

```php
use Bitrix\Main\Error;
use Bitrix\Main\Type\Date;
use Bitrix\UI\DataGrid\AddResult;
use Bitrix\UI\DataGrid\Draft;
use Vendor\Example\Model\OrderTable;

public function create(Draft $draft): AddResult
{
    $result = new AddResult();

    $fields = [
        'TITLE' => $draft->values['TITLE'] ?? '',
        'CREATED' => new Date(),
    ];
    if ($draft->groupFieldId === 'STATUS' && $draft->groupKey !== null && $draft->groupKey !== '')
    {
        $fields['STATUS'] = $draft->groupKey;
    }

    $addResult = OrderTable::add($fields);
    if (!$addResult->isSuccess())
    {
        return $result->addErrors($addResult->getErrors());
    }

    $row = $this->fetchRow($addResult->getId());
    if ($row === null)
    {
        return $result->addError(new Error('Заказ не найден'));
    }

    $group = $draft->groupFieldId === 'STATUS' ? ($fields['STATUS'] ?? 'new') : null;

    return $result->setRow($row)->setPlacement(null, $group);
}
```

## Группировать строки {#grouping}

Интерфейс `GroupedDataSource` отдает группы строк по значению колонки с `groupable: true`. Метод `fetchGroups(Query $query): GroupPage` получает колонку и порядок групп в `$query->grouping`. Отдавайте группы упорядоченными по значению колонки группировки, группу строк без значения — последней. Номер и размер страницы в этом запросе относятся к группам.

Группу описывает объект `Group`:

- `key` — ключ группы, по которому таблица потом запросит ее строки. Пустая строка — группа строк без значения,
- `value` — значение группы в формате ячейки колонки или `null`,
- `count` — число строк в группе,
- `aggregates` — `array`, итоги группы по колонкам. По умолчанию `[]`.

Строки группы таблица запрашивает обычным методом `fetch()`. В запросе `$query->group` содержит ключ группы.

Метод `GroupPage::fromGroups($groups, $query, $totalCount)` собирает страницу групп так же, как `Page::fromRows()`. Прочитайте на одну группу больше размера страницы. Аргумент `$totalCount` — общее число строк во всех группах, а не число групп.

**Пример.** Источник считает заказы по статусам и отдает строки одной группы. Группировать можно только по статусу, поэтому пример не проверяет `$query->grouping->fieldId`.

```php
use Bitrix\Main\ORM\Fields\ExpressionField;
use Bitrix\UI\DataGrid\Group;
use Bitrix\UI\DataGrid\GroupPage;
use Bitrix\UI\DataGrid\Query;
use Bitrix\UI\DataGrid\Value;
use Vendor\Example\Model\OrderTable;

public function fetchGroups(Query $query): GroupPage
{
    $filter = $this->getOrmFilter();

    $items = OrderTable::getList([
        'select' => ['STATUS', 'CNT'],
        'filter' => $filter,
        'group' => ['STATUS'],
        'order' => ['STATUS' => $query->grouping->direction->value],
        'offset' => $query->getOffset(),
        'limit' => $query->getFetchLimit(),
        'runtime' => [new ExpressionField('CNT', 'COUNT(*)')],
    ])->fetchAll();

    $field = $this->getSchema()->getField('STATUS');
    $groups = [];
    foreach ($items as $item)
    {
        $option = $field->getOption($item['STATUS']);
        $groups[] = new Group($item['STATUS'], $option ? Value::enum($option) : null, (int)$item['CNT']);
    }

    $total = $query->withTotal ? OrderTable::getCount($filter) : null;

    return GroupPage::fromGroups($groups, $query, $total);
}
```

В методе `fetch()` сузьте список до группы:

```php
$filter = $this->getOrmFilter();
if ($query->grouping !== null && $query->group !== null)
{
    $filter['=STATUS'] = $query->group;
}
```

Если в колонке бывают пустые значения, сузьте список группы с ключом `''` до строк без значения, а не до строк со значением `''`.

Итоги группы задают ключ `aggregate` колонки и класс `GroupTotal`. Они описаны в разделе [Показать итоги группы](./cells.md#aggregate).

## Вывести дерево {#tree}

Для дерева отдельного интерфейса нет. Если `$query->tree` равен `true`, метод `fetch()` отдает строки верхнего уровня, а при заданном `$query->parentId` — дочерние строки этой строки. У строки с дочерними строками передайте их число в `childCount` или методом `withChildCount()`. Стрелку раскрытия таблица выводит только у строк, у которых число больше нуля. Дочерние строки таблица запрашивает при раскрытии строки.

**Пример.** Источник задач с подзадачами. Число подзадач для строк страницы источник считает одним запросом.

```php
<?php

namespace Vendor\Example\DataGrid;

use Bitrix\Main\ORM\Fields\ExpressionField;
use Bitrix\UI\DataGrid\CellType;
use Bitrix\UI\DataGrid\DataSource;
use Bitrix\UI\DataGrid\Field;
use Bitrix\UI\DataGrid\Page;
use Bitrix\UI\DataGrid\Query;
use Bitrix\UI\DataGrid\Row;
use Bitrix\UI\DataGrid\Schema;
use Bitrix\UI\DataGrid\Value;
use Vendor\Example\Model\TaskTable;

final class TaskTreeDataSource implements DataSource
{
	public function getSchema(): Schema
	{
		return new Schema(
			new Field('TITLE', 'Задача', CellType::Title),
			new Field('ID', 'ID', CellType::Number, width: 80),
		);
	}

	public function fetch(Query $query): Page
	{
		$filter = [];
		if ($query->tree)
		{
			$filter['=PARENT_ID'] = $query->parentId;
		}

		$items = TaskTable::getList([
			'select' => ['ID', 'TITLE'],
			'filter' => $filter,
			'order' => ['ID' => 'asc'],
			'offset' => $query->getOffset(),
			'limit' => $query->getFetchLimit(),
		])->fetchAll();

		$childCount = $query->tree ? $this->countChildren(array_column($items, 'ID')) : [];

		return Page::fromRows(
			$items,
			$query,
			null,
			fn(array $items) => array_map(
				fn(array $item) => $this->toRow($item, (int)($childCount[$item['ID']] ?? 0), $query->tree),
				$items,
			),
		);
	}

	private function countChildren(array $ids): array
	{
		if ($ids === [])
		{
			return [];
		}

		$items = TaskTable::getList([
			'select' => ['PARENT_ID', 'CNT'],
			'filter' => ['@PARENT_ID' => $ids],
			'group' => ['PARENT_ID'],
			'runtime' => [new ExpressionField('CNT', 'COUNT(*)')],
		])->fetchAll();

		return array_column($items, 'CNT', 'PARENT_ID');
	}

	private function toRow(array $item, int $childCount, bool $tree): Row
	{
		$row = new Row(
			(int)$item['ID'],
			[
				'ID' => (int)$item['ID'],
				'TITLE' => Value::title($item['TITLE']),
			],
		);

		return $tree ? $row->withChildCount($childCount) : $row;
	}
}
```

На странице включите дерево параметром таблицы `tree`, он описан в разделе [Сгруппировать строки, вывести дерево, добавить и перенести строки](./index.md#grouping-tree-add-drag).

## Выполнить групповые действия {#group-actions}

Групповое действие меняет выбранные строки, например статус нескольких заказов. Таблица выполняет его шагами. Каждый шаг обрабатывает порцию строк и показывает прогресс.

### Описать действие

Добавьте действия в схему методом `Schema::withGroupActions()`. Параметры `GroupAction`:

- `id` и `title` — идентификатор и название действия,
- `control` — значение, которое пользователь выбирает перед запуском. `GroupActionControl::enum($options)` — вариант из списка, `GroupActionControl::user()` — пользователь, `GroupActionControl::date($withTime)` — дата,
- `icon` — имя иконки набора `Outline` из [`ui.icon-set`](../icons.md),
- `dangerous` — `true` выделяет действие как опасное, например удаление. По умолчанию `false`,
- `confirm` — `true` или текст вопроса перед запуском. По умолчанию `false`.

**Пример.** Действие «Изменить статус» со списком статусов. `$statuses` — массив `EnumOption`, как в `getSchema()`, `$fields` — колонки схемы.

```php
use Bitrix\UI\DataGrid\GroupAction;
use Bitrix\UI\DataGrid\GroupActionControl;
use Bitrix\UI\DataGrid\Schema;

return (new Schema(...$fields))->withGroupActions(
    new GroupAction('setStatus', 'Изменить статус', GroupActionControl::enum($statuses)),
);
```

Контроллер проверяет выбранное значение по `control` и передает его источнику в `$value`:

- для `enum` — `id` варианта, строка,
- для `user` — идентификатор пользователя, положительное целое число,
- для `date` — Unix-время в секундах.

Без `control` значение равно `null`. Неизвестный вариант списка контроллер отклоняет ошибкой `INVALID_VALUE` с текстом «Выберите значение из списка».

### Обработать шаг действия

Реализуйте интерфейс `GroupActionDataSource`. Метод `runGroupAction(string $actionId, GroupActionBatch $batch, string|int|null $value): GroupActionStep` выполняет один шаг. Сервер ничего не хранит между шагами, состояние приходит в `$batch`. Действие, которого нет в схеме, контроллер отклоняет ошибкой `ACTION_NOT_SUPPORTED` до вызова метода. Поэтому источник с одним действием может не проверять `$actionId`.

Шаг выполняется по порядку:

1. Получите идентификаторы порции. Если пользователь отметил строки, их возвращает `$batch->getSelectedIds()`. Если выбраны все строки или целые группы, `$batch->selection->isByFilter()` возвращает `true`. Тогда прочитайте строки фильтра с идентификатором больше `$batch->getLastId()` по возрастанию, не больше `$batch->stepSize`. При выборе целых групп сузьте фильтр, как описано ниже.
2. Передайте порцию в `$batch->begin($ids)`.
3. Для каждой строки проверьте права и выполните действие. Отметьте результат методом `$batch->succeed($id)` или `$batch->fail($id, $message)`. Перед каждой строкой проверяйте `$batch->hasTime()`. Если время шага вышло, остальные строки перейдут в следующий шаг.
4. Верните `$batch->finish($buildRows, $reload)`. Оба аргумента необязательны. Функция `$buildRows` получает идентификаторы измененных строк и возвращает их объекты `Row`, чтобы таблица обновила строки на месте. При выборе всех строк или групп таблица вместо этого перезагружает список. `$reload: true` перезагружает список, например после удаления. По умолчанию `$reload` равен `false`.

Объект `$batch->selection` описывает выбор пользователя:

- `all` равен `true` — выбраны все строки фильтра,
- `groups` — ключи групп, выбранных целиком, `groupingFieldId` — колонка, по которой сгруппированы строки. Ключ `''` — группа строк без значения,
- `ids` — строки, отмеченные по одной. Если выбраны и группы, и отдельные строки, действие выполняется над строками групп и отмеченными строками.

Если `all` равен `false`, а `groups` не пустой, сузьте фильтр страницы до строк выбранных групп и отмеченных строк. Без этого условия действие выполнится над всеми строками фильтра.

Для выбора всех строк и выбора групп на первом шаге посчитайте строки методом `$batch->setTotal()`, если `$batch->needsTotal()` возвращает `true`. Значения фильтра прочитайте методом `$batch->getSnapshot($take)`. Функция `$take` читает значения фильтра и возвращает их массивом из скаляров и массивов. Объекты, например даты, переведите в строки или числа и восстановите после чтения снимка. Метод сохраняет значения первого шага и возвращает их на следующих, поэтому изменение фильтра во время действия не переносит его на другие строки.

**Пример.** Действие меняет статус выбранных заказов. Строки сгруппированы только по статусу, поэтому ключи групп — значения `STATUS`. Выполненные заказы не выбираются флажком, поэтому выборка по фильтру их исключает. Метод `getOrmFilter()` описан в разделе [Применить фильтр страницы](#filter), метод `fetchRow()` — в разделе [Отдать одну строку](#row-source).

```php
use Bitrix\UI\DataGrid\GroupActionBatch;
use Bitrix\UI\DataGrid\GroupActionStep;
use Vendor\Example\Model\OrderTable;

public function runGroupAction(string $actionId, GroupActionBatch $batch, string|int|null $value): GroupActionStep
{
    if ($batch->selection->isByFilter())
    {
        $filter = $batch->getSnapshot(fn() => $this->getOrmFilter());
        $filter['!=STATUS'] = 'done';

        $selection = $batch->selection;
        if (!$selection->all)
        {
            $inGroups = ['@STATUS' => $selection->groups];
            $filter[] = $selection->ids !== []
                ? ['LOGIC' => 'OR', $inGroups, ['@ID' => $selection->ids]]
                : $inGroups;
        }

        if ($batch->needsTotal())
        {
            $batch->setTotal(OrderTable::getCount($filter));
        }
        if ($batch->getLastId() !== null)
        {
            $filter['>ID'] = $batch->getLastId();
        }

        $items = OrderTable::getList([
            'select' => ['ID'],
            'filter' => $filter,
            'order' => ['ID' => 'asc'],
            'limit' => $batch->stepSize,
        ])->fetchAll();
        $ids = array_map('intval', array_column($items, 'ID'));
    }
    else
    {
        $ids = $batch->getSelectedIds();
    }

    $batch->begin($ids);
    foreach ($ids as $id)
    {
        if (!$batch->hasTime())
        {
            break;
        }

        // здесь модуль проверяет право пользователя на заказ $id и при отказе вызывает $batch->fail()

        $updateResult = OrderTable::update($id, ['STATUS' => $value]);
        if ($updateResult->isSuccess())
        {
            $batch->succeed($id);
        }
        else
        {
            $batch->fail($id, implode(', ', $updateResult->getErrorMessages()));
        }
    }

    return $batch->finish(fn(array $ids) => array_filter(array_map($this->fetchRow(...), $ids)));
}
```

Если строка уже в нужном состоянии, передайте `$batch->succeed($id, false)`. Таблица не обновит ее. После последнего шага таблица показывает сообщение «Действие выполнено, обработано: N из M».

Если значение не подходит для всего действия, например выбран несуществующий пользователь, выбросьте `Bitrix\UI\DataGrid\InvalidValueException`. Контроллер вернет ошибку `INVALID_VALUE`.

## Выполнить действие в ячейке {#cell-action}

Интерфейс `CellActionDataSource` выполняет действия в ячейках, например отметку «В избранном», и быстрые действия колонки с целью `QuickActionTarget::Server`. Метод `runCellAction($id, $columnId, $actionId, $active = null): UpdateResult` возвращает строку после действия. Аргумент `$id` — `int` или `string`, `$columnId` и `$actionId` — строки, `$active` — `?bool`.

Параметр `$active` — состояние, в которое переходит переключатель действия. Устанавливайте состояние `$active`, а не переключайте текущее. Тогда повторный или устаревший запрос не вернет переключатель назад. Значение `null` — действие без состояния.

Контроллер отклоняет действие в колонке, которой нет в схеме. Идентификатор действия `$actionId` контроллер не проверяет, неизвестное действие отклоняет источник.

**Пример.** Действие «Закрепить» в колонке задачи. С `reorder: true` таблица после ответа переставляет строку на место из ответа, поэтому `fetch()` сортирует закрепленные задачи первыми.

```php
<?php

namespace Vendor\Example\DataGrid;

use Bitrix\Main\Error;
use Bitrix\UI\DataGrid\CellAction;
use Bitrix\UI\DataGrid\CellActionDataSource;
use Bitrix\UI\DataGrid\Row;
use Bitrix\UI\DataGrid\UpdateResult;
use Bitrix\UI\DataGrid\Value;
use Vendor\Example\Model\TaskTable;

final class PinnedTasksDataSource implements CellActionDataSource
{
	// getSchema() и fetch(), fetch() сортирует строки по 'order' => ['PINNED' => 'desc', 'ID' => 'asc']

	public function runCellAction(int|string $id, string $columnId, string $actionId, ?bool $active = null): UpdateResult
	{
		$result = new UpdateResult();

		// здесь модуль проверяет право пользователя на задачу $id

		if ($columnId !== 'TITLE' || $actionId !== 'pin' || $active === null)
		{
			return $result->addError(new Error('Действие не поддерживается'));
		}

		$updateResult = TaskTable::update($id, ['PINNED' => $active ? 'Y' : 'N']);
		if (!$updateResult->isSuccess())
		{
			return $result->addErrors($updateResult->getErrors());
		}

		$item = TaskTable::getById($id)->fetch();

		return $item ? $result->setRow($this->toRow($item)) : $result->addError(new Error('Задача не найдена'));
	}

	private function toRow(array $item): Row
	{
		$pinned = $item['PINNED'] === 'Y';

		return new Row(
			(int)$item['ID'],
			['TITLE' => Value::title($item['TITLE'])],
			actions: [
				'TITLE' => [new CellAction('pin', $pinned ? 'Открепить' : 'Закрепить', $pinned, hoverOnly: true, reorder: true)],
			],
		);
	}
}
```

Действия в ячейках описывают ключ `actions` строки и класс `CellAction`. Они описаны в разделах [Добавить действие в ячейку](./cells.md#cell-action) и [Добавить быстрое действие](./cells.md#quick-action).

## Сохранить порядок строк и групп {#move}

Перетаскивание строк включает параметр таблицы `rowDrag`, он описан в разделе [Сгруппировать строки, вывести дерево, добавить и перенести строки](./index.md#grouping-tree-add-drag). Порядок хранит источник с интерфейсом `MovableDataSource` и методом `move(RowMove $move): RowMoveResult`.

Свойства `RowMove`:

- `id` — `int` или `string`, перенесенная строка, `ids` — `array`, все строки блока по порядку списка. При переносе одной строки `ids` равен `[id]`,
- `targetId` — `int`, `string` или `null`, соседняя строка, `null` — начало списка, группы или дочерних строк,
- `position` — сторона соседа, `RowMovePosition::Before` или `RowMovePosition::After`. По умолчанию `After`,
- `groupFieldId` и `groupKey` — `?string`, колонка группировки и группа, куда перенесена строка. Пустой ключ — группа без значения,
- `tree` — `bool`, перенос в дереве, `parentId` — `int`, `string` или `null`, новая родительская строка.

Контроллер проверяет только формат запроса. Источник проверяет права, то, что сосед и родительская строка из того же списка и что строка не переходит под свою дочернюю. Если хотя бы одна строка блока не проходит проверку, откажите в переносе всего блока.

Ключи `changeGroup` и `changeParent` параметра `rowDrag` ограничивают только интерфейс. Если перенос в другую группу или под другую строку запрещен, проверьте это в `move()`. Перенос в другую группу записывает строке значение колонки группировки, поэтому проверьте право на изменение этой колонки у каждой строки блока.

Измененные строки верните методом `RowMoveResult::addRow()`. Чтобы отказать, добавьте ошибку в результат.

В сгруппированной таблице `groupFieldId` и `groupKey` приходят при каждом переносе, в том числе внутри группы. Чтобы запретить перенос в другую группу, сравните `groupKey` с текущим значением колонки у строк блока.

**Пример.** Метод `move()` не дает перенести заказ в другой статус. Сохранение порядка зависит от того, как модуль хранит сортировку. Метод `fetchRow()` описан в разделе [Отдать одну строку](#row-source).

```php
use Bitrix\Main\Error;
use Bitrix\UI\DataGrid\RowMove;
use Bitrix\UI\DataGrid\RowMoveResult;
use Vendor\Example\Model\OrderTable;

public function move(RowMove $move): RowMoveResult
{
    $result = new RowMoveResult();

    if ($move->groupFieldId === 'STATUS')
    {
        $count = OrderTable::getCount(['@ID' => $move->ids, '!=STATUS' => $move->groupKey]);
        if ($count > 0)
        {
            return $result->addError(new Error('Заказ нельзя перенести в другой статус'));
        }
    }

    // код модуля сохраняет порядок строк $move->ids рядом со строкой $move->targetId

    foreach ($move->ids as $id)
    {
        $row = $this->fetchRow($id);
        if ($row !== null)
        {
            $result->addRow($row);
        }
    }

    return $result;
}
```

Перетаскивание групп требует интерфейса `MovableGroupsDataSource` — он расширяет `GroupedDataSource`. Метод `moveGroup(GroupMove $move): Bitrix\Main\Result` переносит группу.

Свойства `GroupMove`:

- `fieldId` — `string`, колонка группировки,
- `key` — `string`, ключ перенесенной группы. `''` — группа строк без значения,
- `targetKey` — `?string`, ключ соседней группы. `null` — первое место, `''` — группа строк без значения,
- `position` — сторона соседа, `RowMovePosition::Before` или `RowMovePosition::After`. По умолчанию `After`.

Источник решает, что значит порядок групп, например порядок вариантов колонки. Проверьте, что `key` и `targetKey` — группы этой колонки, и откажите на неизвестный ключ.

Чтобы пользователь мог перетаскивать группы, передайте в параметр таблицы `rowDrag` ключ `groups: true`.

## Вывести пользовательские поля {#user-fields}

Класс `Bitrix\UI\DataGrid\UserField\UserFieldMapper` превращает пользовательские поля в колонки и значения таблицы. Класс работает с массивами описаний полей из `CUserTypeManager::GetUserFields()`. Методы вызывайте у объекта класса — `new UserFieldMapper()`.

| Метод | Что делает |
|---|---|
| `getType(array $userField): CellType` | Возвращает тип ячейки для пользовательского поля |
| `toField(array $userField, ?int $width = null, ?FieldFilter $filter = null): Field` | Создает колонку. `$filter` — поле фильтра для [фильтра по значению ячейки](./cells.md#filter-by-value). `id` колонки — `FIELD_NAME` поля, заголовок — подпись поля в списке или форме на текущем языке. Сортировку и правку метод не включает |
| `preload(array $userFields, array $values): void` | Загружает пользователей, файлы и связанные элементы для всех строк страницы за один раз. `$values` — исходные значения полей, по массиву на строку |
| `toValue(array $userField, mixed $raw): mixed` | Возвращает значение ячейки для исходного значения поля |

Вызывайте `toField()` в `getSchema()`, а `preload()` и `toValue()` — в `fetch()` до сборки строк. Метод `preload()` вызовите один раз для всех строк страницы. Пользовательские поля описаны в статье [Пользовательские поля](../../cms-basics/userfields.md).

**Пример.** Источник выводит все пользовательские поля задачи. Значения полей `UF_*` источник читает выборкой ORM-таблицы с методом `getUfId()`. Множественное поле приходит массивом, дата — объектом `Date`, метод `toValue()` принимает оба.

```php
<?php

namespace Vendor\Example\DataGrid;

use Bitrix\UI\DataGrid\CellType;
use Bitrix\UI\DataGrid\DataSource;
use Bitrix\UI\DataGrid\Field;
use Bitrix\UI\DataGrid\Page;
use Bitrix\UI\DataGrid\Query;
use Bitrix\UI\DataGrid\Row;
use Bitrix\UI\DataGrid\Schema;
use Bitrix\UI\DataGrid\UserField\UserFieldMapper;
use Bitrix\UI\DataGrid\Value;
use Vendor\Example\Model\TaskTable;

final class TaskUserFieldsDataSource implements DataSource
{
	private UserFieldMapper $mapper;
	private ?array $userFields = null;

	public function __construct()
	{
		$this->mapper = new UserFieldMapper();
	}

	public function getSchema(): Schema
	{
		$fields = [new Field('TITLE', 'Задача', CellType::Title)];
		foreach ($this->getUserFields() as $userField)
		{
			$fields[] = $this->mapper->toField($userField);
		}

		return new Schema(...$fields);
	}

	public function fetch(Query $query): Page
	{
		$userFields = $this->getUserFields();

		$items = TaskTable::getList([
			'select' => array_merge(['ID', 'TITLE'], array_keys($userFields)),
			'order' => ['ID' => 'asc'],
			'offset' => $query->getOffset(),
			'limit' => $query->getFetchLimit(),
		])->fetchAll();

		return Page::fromRows($items, $query, null, function (array $items) use ($userFields)
		{
			$this->mapper->preload($userFields, $items);

			return array_map(fn(array $item) => $this->toRow($item, $userFields), $items);
		});
	}

	private function getUserFields(): array
	{
		global $USER_FIELD_MANAGER;

		return $this->userFields ??= $USER_FIELD_MANAGER->GetUserFields(TaskTable::getUfId(), 0, LANGUAGE_ID);
	}

	private function toRow(array $item, array $userFields): Row
	{
		$values = ['TITLE' => Value::title($item['TITLE'])];
		foreach ($userFields as $name => $userField)
		{
			$values[$name] = $this->mapper->toValue($userField, $item[$name] ?? null);
		}

		return new Row((int)$item['ID'], $values);
	}
}
```

Типы полей отображаются в типы ячеек:

- строка, адрес и форматированный текст — `text`,
- целое и дробное число — `number`,
- да/нет — `boolean`,
- дата и дата со временем — `date` и `datetime`,
- список, статус CRM, highload-блок и раздел инфоблока — `enum`,
- элемент инфоблока, привязка CRM и ссылка — `link`,
- сотрудник — `user`, множественный — `users`,
- деньги — `money`,
- файл и файл Диска — `file`,
- остальные типы — `text` с публичным текстом значения.

Поле highload-блока или раздела инфоблока, в котором больше 200 элементов, выводится как `text`.

## Обработать ошибки {#errors}

Контроллер возвращает ошибки с кодами из `Bitrix\UI\DataGrid\ErrorCode`. Таблица показывает текст ошибки пользователю.

| Код | Когда возникает |
|---|---|
| `INVALID_QUERY` | При неверном запросе таблицы, например сортировке по несортируемой колонке |
| `INVALID_VALUE` | При значении, которое не подходит по типу колонки или по `control` группового действия, а также при `InvalidValueException` из источника |
| `FIELD_NOT_EDITABLE` | При правке колонки, которая не редактируется, или если источник не реализует `EditableDataSource` |
| `ACCESS_DENIED` | Код для отказа в доступе. `GridController` его не использует. Добавьте ошибку с этим кодом в своем контроллере или источнике, как в разделе [Создать контроллер](#controller) |
| `NOT_FOUND` | При запросе строки, которой нет, если `fetchRow()` вернул `null` |
| `ACTION_NOT_SUPPORTED` | При запросе возможности, интерфейс которой источник не реализует, при действии в колонке, которой нет в схеме, и при групповом действии, которого нет в схеме |

Ошибки из `UpdateResult`, `AddResult` и `RowMoveResult` контроллер передает таблице с их текстом. Эти классы наследуют `Bitrix\Main\Result`, работа с ошибками результата описана в статье [Результат работы и ошибки](../../framework/results-and-errors.md).

## Связанные материалы

-  [Таблица ui.data-grid](./index.md)

-  [Колонки и ячейки ui.data-grid](./cells.md)

-  [Управление таблицей ui.data-grid из JavaScript](./js.md)

-  [Контроллеры](../../framework/controllers.md)

-  [Фильтр main.ui.filter](../main-ui-filter.md)
