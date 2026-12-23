---
title: Grid\Component\GridComponent — основа компонента с гридом
description: Абстрактный класс Bitrix\Main\Grid\Component\GridComponent обрабатывает запрос грида, заполняет навигацию и строки и подключает шаблон компонента. Наследник создает грид и выбирает данные.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Component`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `GridComponent` — основа для компонента, который выводит серверный грид [Grid](../../grid/index.md). Класс сам вызывает шаги в нужном порядке. Сначала он обрабатывает действия грида, затем заполняет навигацию и строки и в конце подключает шаблон. Наследнику остается создать грид и выбрать данные.

Класс наследует `CBitrixComponent`. Наследника объявите в файле `class.php` компонента. Подробнее об этом файле — в статье [Компоненты](../../../../../framework/components.md#class-php).

Если грид выводит обычная страница без своего компонента, выполните те же шаги в коде страницы. Описание шагов — в разделе [Как вывести грид](../../grid/index.md#show-grid).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [executeComponent](execute-component.md) | Обрабатывает запрос, заполняет грид и подключает шаблон | |

## Как создать компонент {#extend}

Наследник обязан реализовать два защищенных метода.

| Метод | Что делает |
| --- | --- |
| `createGrid(): Grid` | Создает и возвращает объект грида |
| `fillRows(Grid $grid): void` | Выбирает данные и передает их в грид методом [setRawRows](../../grid/set-raw-rows.md) |

Следующий защищенный метод переопределите, если у грида есть навигация.

| Метод | Что делает | Если не переопределить |
| --- | --- | --- |
| `fillPagination(Grid $grid): void` | Передает в навигацию количество записей методом [setRecordCount](../../../ui/page-navigation/set-record-count.md) | Ничего не делает |

В методе `fillRows` всегда вызывайте `setRawRows`, даже если данных нет. Без этого вызова подготовка строк в шаблоне завершится ошибкой `Error`. Для пустого списка передайте пустой массив.

Класс не проверяет права пользователя. Проверьте их в методе `executeComponent` наследника до вызова `parent::executeComponent()`.

## Что получает шаблон {#result}

Шаблон компонента получает в `$arResult` два ключа:

#|
|| Ключ | Описание ||
|| ~GRID<br>[Grid](../../grid/index.md) | Содержит объект грида с заполненными строками. Передайте его в метод [ComponentParams::get](../component-params/get.md), чтобы собрать параметры компонента `main.ui.grid` ||
|| ~FILTER<br>[Filter](../../../filter/filter/index.md), `null` | Содержит фильтр грида или `null`, если грид не создает фильтр ||
|#

## Наследники {#descendants}

Абстрактный класс `Bitrix\Main\Grid\Component\TabletGridComponent` выбирает данные из ORM-класса. Его наследник реализует методы `createGrid` и `getTablet`. Метод `getTablet(): string` возвращает имя ORM-класса. Класс `TabletGridComponent` получает количество записей методом `getCount`, а строки — методом `getList` с параметрами [getOrmParams](../../grid/get-orm-params.md).

Если грид с навигацией не создает фильтр, переопределите в наследнике `TabletGridComponent` метод `fillPagination` и передайте в `getCount` условие `$grid->getOrmFilter() ?? []`. Базовый метод передает `null`, и запрос завершается ошибкой `TypeError`.

## Примеры {#example}

**Пример.** Компонент выводит группы пользователей с навигацией. Грид показывает идентификатор и название группы и экранирует название. Компонент доступен только администратору. Содержимое файла `class.php`:

```php
<?php
use Bitrix\Main\Engine\CurrentUser;
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider\TabletColumnsProvider;
use Bitrix\Main\Grid\Component\GridComponent;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Pagination\PaginationFactory;
use Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler;
use Bitrix\Main\Grid\Row\Assembler\OnlyFieldsRowAssembler;
use Bitrix\Main\Grid\Row\Rows;
use Bitrix\Main\Grid\Settings;
use Bitrix\Main\Grid\TabletGrid;
use Bitrix\Main\GroupTable;
use Bitrix\Main\UI\PageNavigation;

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

final class DemoGroupGrid extends TabletGrid
{
    protected function getTabletClass(): string
    {
        return GroupTable::class;
    }

    protected function createColumns(): Columns
    {
        return new Columns(
            new TabletColumnsProvider($this->getEntity(), ['ID', 'NAME'])
        );
    }

    protected function createRows(): Rows
    {
        return new Rows(
            new OnlyFieldsRowAssembler(
                $this->getVisibleColumnsIds(),
                new StringFieldAssembler(['NAME'])
            )
        );
    }

    protected function createPagination(): ?PageNavigation
    {
        return (new PaginationFactory($this, $this->getPaginationStorage()))->create();
    }
}

final class DemoGroupGridComponent extends GridComponent
{
    public function executeComponent(): void
    {
        if (!CurrentUser::get()->isAdmin())
        {
            ShowError('Access denied');

            return;
        }

        parent::executeComponent();
    }

    protected function createGrid(): Grid
    {
        return new DemoGroupGrid(new Settings(['ID' => 'demo_group_grid']));
    }

    protected function fillPagination(Grid $grid): void
    {
        $grid->getPagination()->setRecordCount(
            GroupTable::getCount($grid->getOrmFilter() ?? [])
        );
    }

    protected function fillRows(Grid $grid): void
    {
        $grid->setRawRows(
            GroupTable::getList($grid->getOrmParams())
        );
    }
}
```

Шаблон `templates/.default/template.php` передает грид в компонент `main.ui.grid`:

```php
<?php
use Bitrix\Main\Grid\Component\ComponentParams;

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

/** @var array $arResult */
/** @var CMain $APPLICATION */

$APPLICATION->IncludeComponent(
    'bitrix:main.ui.grid',
    '',
    ComponentParams::get($arResult['~GRID'])
);
```

## Смотрите также

- [Grid\Grid](../../grid/index.md)
- [Grid\TabletGrid](../../tablet-grid/index.md)
- [Grid\Component\ComponentParams](../component-params/index.md)
- [Компоненты](../../../../../framework/components.md)
