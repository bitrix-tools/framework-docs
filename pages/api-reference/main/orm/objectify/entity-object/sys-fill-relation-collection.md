---
title: Загрузить коллекцию связи EntityObject::sysFillRelationCollection
description: Метод EntityObject::sysFillRelationCollection загружает из базы данных ключи связанных записей коллекции OneToMany или ManyToMany и возвращает коллекцию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::sysFillRelationCollection` возвращает коллекцию связи `OneToMany` или [`ManyToMany`](../../fields/relations/many-to-many/index.md). Если коллекция еще не загружена, метод выбирает из базы данных первичные ключи связанных записей методом [fill](fill.md) и отмечает коллекцию загруженной.

Ядро вызывает метод само:

- из [delete](delete.md) — для связей `OneToMany` с правилом удаления `CascadePolicy::FOLLOW`, чтобы удалить связанные записи,
- из `sysRemoveAllFromCollection`, чтобы удалить из коллекции все объекты.

В коде приложения метод нужен, чтобы загрузить состав коллекции без полей связанных записей. Чтобы загрузить и поля, используйте `fill` с именем поля, например `fillMeasures()`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function sysFillRelationCollection($field)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| field\* | `string`, `OneToMany`, `ManyToMany` | Задает имя поля связи в верхнем регистре, например `MEASURES`, или объект поля |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает коллекцию [Collection](../collection/index.md) связанных объектов. У объектов коллекции заполнен только первичный ключ.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Коллекция не загружена, а у объекта нет первичного ключа |
| `Bitrix\Main\ArgumentException` | У ORM-класса нет поля с таким именем |

## Особенности

Метод не переводит имя поля в верхний регистр. Если передать имя в нижнем регистре, например `measures`, метод вернет пустую коллекцию, а загруженные записи окажутся в коллекции поля `MEASURES`.

## Примеры

**Пример.** Код создает временные таблицы, добавляет группу с двумя единицами измерения и загружает коллекцию группы. Блок `finally` удаляет таблицы:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\OneToMany;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Query\Join;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMeasureGroupTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measure_groups';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('NAME'),
            new OneToMany('MEASURES', DemoMeasureTable::class, 'GROUP'),
        ];
    }
}

class DemoMeasureTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measures';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            new IntegerField('GROUP_ID'),
            new Reference('GROUP', DemoMeasureGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID')),
        ];
    }
}

DemoMeasureGroupTable::getEntity()->createDbTable();
DemoMeasureTable::getEntity()->createDbTable();

try
{
    $groupId = DemoMeasureGroupTable::add(['NAME' => 'Mass'])->getId();
    DemoMeasureTable::add(['CODE' => 'kg', 'GROUP_ID' => $groupId]);
    DemoMeasureTable::add(['CODE' => 'g', 'GROUP_ID' => $groupId]);

    $group = DemoMeasureGroupTable::wakeUpObject($groupId);
    $measures = $group->sysFillRelationCollection('MEASURES');
    $first = $measures->getAll()[0];

    echo $measures->count() . ' '
        . var_export($group->isMeasuresFilled(), true) . ' '
        . var_export($first->isCodeFilled(), true);
}
finally
{
    $connection = Application::getConnection();
    $connection->dropTable(DemoMeasureTable::getTableName());
    $connection->dropTable(DemoMeasureGroupTable::getTableName());
}
```

Код выведет `2 true false`. Коллекция загружена, но поле `CODE` у ее объектов не выбрано.

## Смотрите также

- [EntityObject::fill](fill.md)
- [Collection](../collection/index.md)
