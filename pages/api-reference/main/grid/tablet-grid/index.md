---
title: Grid\TabletGrid — грид по полям ORM-класса
description: Абстрактный класс Bitrix\Main\Grid\TabletGrid создает колонки грида по скалярным полям ORM-класса. Наследник возвращает имя ORM-класса в методе getTabletClass.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `TabletGrid` — основа для грида, который выводит записи одного ORM-класса. В отличие от базового класса [Grid](../grid/index.md), он сам создает колонки по скалярным полям ORM-класса. Наследнику достаточно вернуть имя ORM-класса.

Класс не выбирает данные. Количество записей и строки передает код страницы или компонент, например наследник [GridComponent](../component/grid-component/index.md). Порядок шагов — в разделе [Как вывести грид](../grid/index.md#show-grid).

Если грид собирает колонки из нескольких источников, наследуйте его от [Grid](../grid/index.md) или переопределите метод `createColumns`.

## Как создать грид {#extend}

Класс наследует конструктор `__construct(Settings $settings)` от [Grid](../grid/index.md). Передайте в него [настройки грида](../settings/index.md).

Наследник обязан реализовать один метод — `getTabletClass(): string`. Он защищенный и абстрактный. Метод возвращает полное имя ORM-класса, то есть наследника [DataManager](../../orm/data/data-manager/index.md).

Следующий метод переопределите при необходимости.

| Метод | Что возвращает | Если не переопределить |
| --- | --- | --- |
| `createColumns(): Columns` | [Коллекцию колонок](../column/columns/index.md) | Коллекция с одним провайдером [TabletColumnsProvider](../column/data-provider/tablet-columns-provider/index.md) для всех скалярных полей, кроме приватных. Все колонки видны, доступны для сортировки и редактирования |

Внутри наследника доступны защищенные методы, которые нельзя переопределить.

| Метод | Что возвращает |
| --- | --- |
| `getEntity(): Entity` | Объект [Entity](../../orm/entity/index.md) ORM-класса. Он нужен, чтобы создать `TabletColumnsProvider` с другим набором полей |
| `getDataManager(): DataManager` | Новый объект ORM-класса при каждом вызове |

Оба метода берут имя класса из `getTabletClass`. Если такого класса нет, PHP выбрасывает `ReflectionException`. Если класс не наследует `DataManager`, PHP выбрасывает `TypeError`.

{% note warning "" %}

Класс не меняет подготовку строк. Базовый метод `createRows` выводит значения полей без экранирования HTML. Если в таблице есть текст от пользователей, переопределите `createRows` и экранируйте текстовые колонки, как в [примере](#example).

{% endnote %}

Класс `TabletGrid` не создает панель действий, фильтр и навигацию. Методы, которые создают эти части, — в разделе [Как создать свой грид](../grid/index.md#create-grid).

## Наследование {#inheritance}

Класс наследует [Grid\Grid](../grid/index.md) и не объявляет новых открытых методов. Все [методы базового класса](../grid/index.md) работают так же, как в родителе.

## Примеры {#example}

**Пример.** Наследник показывает два поля из трех и экранирует название. Код передает в грид строку из массива и не обращается к таблице ORM-класса:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider\TabletColumnsProvider;
use Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler;
use Bitrix\Main\Grid\Row\Assembler\OnlyFieldsRowAssembler;
use Bitrix\Main\Grid\Row\Rows;
use Bitrix\Main\Grid\Settings;
use Bitrix\Main\Grid\TabletGrid;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitTable extends DataManager
{
    public static function getTableName(): string
    {
        return 'demo_unit';
    }

    public static function getMap(): array
    {
        return [
            (new IntegerField('ID'))
                ->configurePrimary()
                ->configureAutocomplete()
            ,
            new StringField('TITLE'),
            new StringField('IMPORT_CODE'),
        ];
    }
}

class DemoUnitGrid extends TabletGrid
{
    protected function getTabletClass(): string
    {
        return DemoUnitTable::class;
    }
}

final class DemoShortUnitGrid extends DemoUnitGrid
{
    protected function createColumns(): Columns
    {
        return new Columns(
            new TabletColumnsProvider($this->getEntity(), ['ID', 'TITLE'])
        );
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
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
echo implode(', ', array_keys($grid->getColumns()->getColumns())) . PHP_EOL;

$shortGrid = new DemoShortUnitGrid(new Settings(['ID' => 'demo_short_units_grid']));
$shortGrid->setRawRows([
    ['ID' => 1, 'TITLE' => 'North & West'],
]);

echo implode(', ', $shortGrid->getOrmSelect()) . PHP_EOL;
echo $shortGrid->prepareRows()[0]['columns']['TITLE'];
```

Код выведет:

```text
ID, TITLE, IMPORT_CODE
ID, TITLE
North &amp; West
```

## Смотрите также

- [Grid\Grid](../grid/index.md)
- [Grid\Column\DataProvider\TabletColumnsProvider](../column/data-provider/tablet-columns-provider/index.md)
- [Grid\Component\GridComponent](../component/grid-component/index.md)
- [Грид main.ui.grid](../../../../ui/main-ui-grid.md)
