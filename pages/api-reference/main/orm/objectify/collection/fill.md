---
title: Загрузить поля объектов Collection::fill
description: Метод Collection::fill загружает недостающие поля всех объектов коллекции одним запросом к базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::fill` загружает недостающие поля всех объектов коллекции одним запросом. Метод нужен, когда коллекцию создали по ключам через [DataManager::wakeUpCollection](../../data/data-manager/wake-up-collection.md) или выбрали без части полей. Для одного объекта есть метод [EntityObject::fill](../entity-object/fill.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function fill($fields = FieldTypeMask::ALL)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| fields | `string`, `array`, `int` | Задает поля для загрузки — имя поля, массив имен или маску типов полей — константу класса `Bitrix\Main\ORM\Fields\FieldTypeMask`, например `FieldTypeMask::SCALAR`. По умолчанию — `FieldTypeMask::ALL`, все поля |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Если передать одно имя поля строкой или массивом из одного элемента, метод возвращает значения этого поля:

- для обычного поля — массив значений всех объектов, как магический метод `get<Поле>List()`,
- для поля-связи — коллекцию связанных объектов, как `get<Связь>Collection()`.

В остальных случаях метод возвращает `null`.

Магический вызов `fill<Поле>()`, например `fillName()`, работает как `fill(['NAME'])`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | В коллекции есть новый объект без первичного ключа, и у него не загружены запрошенные поля |
| `Bitrix\Main\SystemException` | У таблицы нет поля с переданным именем, сообщение начинается с `Unknown field definition`. Исключение возникает при запросе, для пустой коллекции метод возвращает `null` |

## Особенности

- Метод загружает только поля, которые еще не загружены из базы данных. Метод не перечитывает загруженные поля.
- В запрос попадают только объекты, которым не хватает полей. Если всем объектам хватает полей, запроса нет.
- Запрос отбирает объекты по первичному ключу — условием `IN` для простого ключа, условиями через `OR` для составного.
- Метод записывает загруженные значения в те же объекты коллекции и не создает новых объектов.

## Примеры

**Пример 1.** Код создает коллекцию языков по ключам и загружает названия. Метод возвращает список названий, потому что код запрашивает одно поле:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);
$names = $languages->fill('NAME');

echo implode(',', $names);
```

Код выведет `English,Russian`.

**Пример 2.** Код загружает поле-связь `GROUP` у коллекции единиц измерения. Метод возвращает коллекцию групп. Блок `finally` удаляет временные таблицы:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Query\Join;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoGroupTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_col_groups';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('TITLE'),
        ];
    }
}

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_col_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            new IntegerField('GROUP_ID'),
            new Reference('GROUP', DemoGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID')),
        ];
    }
}

DemoGroupTable::getEntity()->createDbTable();
DemoUnitTable::getEntity()->createDbTable();

try
{
    DemoGroupTable::add(['TITLE' => 'mass']);
    DemoGroupTable::add(['TITLE' => 'length']);
    DemoUnitTable::add(['CODE' => 'kg', 'GROUP_ID' => 1]);
    DemoUnitTable::add(['CODE' => 'm', 'GROUP_ID' => 2]);

    $units = DemoUnitTable::wakeUpCollection([1, 2]);
    $groups = $units->fill('GROUP');

    echo get_class($groups) . ' ' . implode(',', $groups->getTitleList());
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
    Application::getConnection()->dropTable(DemoGroupTable::getTableName());
}
```

Код выведет `EO_DemoGroup_Collection mass,length`.

## Смотрите также

- [EntityObject::fill](../entity-object/fill.md)
- [DataManager::wakeUpCollection](../../data/data-manager/wake-up-collection.md)
- [Коллекции](../../../../../orm/collections.md)
