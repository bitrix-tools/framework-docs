---
title: Grid\Column\DataProvider\TabletColumnsProvider — колонки грида по полям ORM-класса
description: Класс Bitrix\Main\Grid\Column\DataProvider\TabletColumnsProvider создает колонки грида по скалярным полям ORM-класса. Провайдер берет из описания поля название, тип и сортировку колонки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Column\DataProvider`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `TabletColumnsProvider` — готовый [провайдер колонок](../index.md) для грида, который выводит записи ORM-класса. Провайдер создает по одной колонке на каждое скалярное поле, поэтому колонки не нужно описывать вручную.

Объект провайдера передайте в конструктор коллекции [Columns](../../columns/index.md). Если грид показывает записи одного ORM-класса, унаследуйте его от [TabletGrid](../../../tablet-grid/index.md). Этот класс сам создает провайдер для всех полей.

Для пользовательских полей подходит провайдер [UfColumnsProvider](../uf-columns-provider/index.md). Чтобы задать колонки вручную, создайте наследника [DataProvider](../index.md).

## Как создать провайдер {#create}

Конструктор принимает объект ORM-класса и настройки набора колонок:

```php
public function __construct(
    private Entity $ormEntity,
    private ?array $selectFields = null,
    private ?array $defaultFields = null,
    private bool $isDefaultShow = true,
)
```

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ormEntity\* | [Bitrix\Main\ORM\Entity](../../../../orm/entity/index.md) | Задает объект `Entity`, поля которого станут колонками. Метод `getEntity` ORM-класса возвращает этот объект |
| selectFields | `array`, `null` | Задает имена полей, для которых нужны колонки. По умолчанию — `null`. Если передать `null` или пустой массив, провайдер берет все скалярные поля, кроме приватных |
| defaultFields | `array`, `null` | Задает имена полей, колонки которых видны, пока пользователь не настроил грид. По умолчанию — `null` |
| isDefaultShow | `bool` | Задает, видны ли все колонки по умолчанию. Провайдер учитывает параметр, только если `defaultFields` пуст. По умолчанию — `true` |

Конструктор не принимает [настройки грида](../../../settings/index.md) и не вызывает конструктор родителя. Поэтому в наследнике `TabletColumnsProvider` вызов `getSettings` завершается ошибкой `Error`. Если наследнику нужны настройки, передайте их в конструктор наследника и сохраните в его свойстве.

## Чем отличается эта реализация {#implementation}

Класс не объявляет новых открытых методов.

| Метод | Чем отличается эта реализация |
| --- | --- |
| [prepareColumns](../prepare-columns.md) | Обходит поля ORM-класса и возвращает массив колонок `Column`. Ключи массива — имена полей, порядок — как в описании ORM-класса |

## Какие поля не попадают в колонки {#skipped-fields}

Провайдер не создает колонки для таких полей:

- связей, вычисляемых полей `ExpressionField` и других нескалярных полей,
- приватных полей, если `selectFields` пуст,
- полей, которых нет в `selectFields`, если этот массив заполнен.

Имя нескалярного поля в `selectFields` ничего не меняет.

{% note warning "" %}

Не передавайте приватные поля в `selectFields`. Провайдер создаст для такого поля колонку. Если колонка видна, выборка методом `getList` с параметрами [getOrmParams](../../../grid/get-orm-params.md) завершится исключением `SystemException`. Запрос ORM разрешает приватные поля только с параметром `private_fields`.

Провайдер определяет приватное поле только по отметке, которую возвращает метод [isPrivate](../../../../orm/fields/scalar-field/is-private.md). Если в таблице есть поля со служебными данными без этой отметки, перечислите в `selectFields` только те поля, которые можно показать пользователю.

{% endnote %}

## Как поле превращается в колонку {#column}

Провайдер заполняет колонку [Column](../../column/index.md) из описания поля:

- идентификатор и список полей для запроса — имя поля,
- название — заголовок поля из метода `getTitle` или имя поля, если заголовка нет,
- сортировка — имя поля, поэтому сортировать можно по любой колонке,
- редактирование — включено для всех колонок, в том числе для первичного ключа и поля с автоинкрементом,
- видимость по умолчанию — зависит от `defaultFields` и `isDefaultShow`.

Тип колонки зависит от класса поля.

| Класс поля | Константа `Bitrix\Main\Grid\Column\Type` | Значение |
| --- | --- | --- |
| `FloatField` и его наследник `DecimalField` | `Type::FLOAT` | `double` |
| `IntegerField` | `Type::INT` | `int` |
| `BooleanField` | `Type::CHECKBOX` | `checkbox` |
| `DateField` и его наследник [DatetimeField](../../../../orm/fields/datetime-field/index.md) | `Type::DATE` | `date` |
| Остальные скалярные поля, например `StringField`, [EnumField](../../../../orm/fields/enum-field/index.md) и [ArrayField](../../../../orm/fields/array-field/index.md) | `Type::TEXT` | `text` |

Для поля `EnumField` провайдер не создает список значений. Пользователь увидит в редакторе обычное текстовое поле. Чтобы вывести список, измените колонку в наследнике.

## Как изменить колонки {#extend}

Наследник может переопределить защищенные методы.

| Метод | Что делает | Если не переопределить |
| --- | --- | --- |
| `createColumnByField(ScalarField $field): Column` | Создает колонку по полю | Задает название, тип, сортировку и редактирование по правилам из раздела [Как поле превращается в колонку](#column) |
| `getColumnTypeByField(ScalarField $field): string` | Возвращает тип колонки | Выбирает тип по классу поля |

Метод `prepareColumns` задает видимость по умолчанию после `createColumnByField`, поэтому вызов `setDefault` в `createColumnByField` не действует. Видимость задайте параметрами конструктора.

Провайдер не вызывает защищенные методы родителя `createColumn` и `createColumns`. Если переопределить эти методы, колонки не изменятся.

## Наследование {#inheritance}

Класс наследует [Grid\Column\DataProvider](../index.md).

## Примеры

**Пример 1.** ORM-класс описывает шесть полей. Провайдер создает колонки для четырех из них. Колонок нет у приватного поля `SECRET_CODE` и у вычисляемого поля `TITLE_LENGTH`. Код не обращается к таблице ORM-класса:

```php
<?php
use Bitrix\Main\Grid\Column\DataProvider\TabletColumnsProvider;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\DatetimeField;
use Bitrix\Main\ORM\Fields\ExpressionField;
use Bitrix\Main\ORM\Fields\FloatField;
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
            (new StringField('TITLE'))
                ->configureTitle('Unit title')
            ,
            new FloatField('WEIGHT'),
            new DatetimeField('CREATED_AT'),
            (new StringField('SECRET_CODE'))
                ->configurePrivate()
            ,
            new ExpressionField('TITLE_LENGTH', 'LENGTH(%s)', ['TITLE']),
        ];
    }
}

$provider = new TabletColumnsProvider(
    DemoUnitTable::getEntity(),
    null,
    ['ID', 'TITLE']
);

foreach ($provider->prepareColumns() as $id => $column)
{
    echo $id . ': ' . $column->getName()
        . ', ' . $column->getType()
        . ', ' . ($column->isDefault() ? 'shown' : 'hidden')
        . PHP_EOL
    ;
}
```

Код выведет:

```text
ID: ID, int, shown
TITLE: Unit title, text, shown
WEIGHT: WEIGHT, double, hidden
CREATED_AT: CREATED_AT, date, hidden
```

**Пример 2.** Наследник запрещает редактировать первичный ключ, а для поля `STATUS` создает список значений:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\DataProvider\TabletColumnsProvider;
use Bitrix\Main\Grid\Column\Editable\ListConfig;
use Bitrix\Main\Grid\Column\Type;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\EnumField;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\ScalarField;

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
            (new EnumField('STATUS'))
                ->configureValues(['NEW', 'DONE'])
            ,
        ];
    }
}

final class DemoUnitColumnsProvider extends TabletColumnsProvider
{
    protected function createColumnByField(ScalarField $field): Column
    {
        $column = parent::createColumnByField($field);

        if ($field->isPrimary())
        {
            $column->setEditable(false);
        }

        if ($field->getName() === 'STATUS')
        {
            $column
                ->setType(Type::DROPDOWN)
                ->setEditable(
                    new ListConfig('STATUS', ['NEW' => 'New', 'DONE' => 'Done'])
                )
            ;
        }

        return $column;
    }
}

$columns = (new DemoUnitColumnsProvider(DemoUnitTable::getEntity()))->prepareColumns();

var_dump($columns['ID']->isEditable());
echo $columns['STATUS']->getType() . PHP_EOL;
echo $columns['STATUS']->getEditable()->getType();
```

Код выведет:

```text
bool(false)
list
DROPDOWN
```

## Смотрите также

- [Grid\TabletGrid](../../../tablet-grid/index.md)
- [Grid\Column\DataProvider\UfColumnsProvider](../uf-columns-provider/index.md)
- [Grid\Column\Column](../../column/index.md)
- [Grid\Column\Columns](../../columns/index.md)
