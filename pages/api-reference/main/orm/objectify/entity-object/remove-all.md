---
title: Удалить все объекты из связи EntityObject::removeAll
description: Метод EntityObject::removeAll загружает коллекцию связи OneToMany или ManyToMany объекта ORM и удаляет из нее все объекты. Метод save записывает изменения в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::removeAll` удаляет из коллекции связи `OneToMany` или [`ManyToMany`](../../fields/relations/many-to-many/index.md) все объекты. Если коллекция не загружена, метод сначала загружает из базы данных первичные ключи связанных записей. Метод [save](save.md) записывает изменение. Это универсальная форма именованных методов вида `removeAllUnits`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function removeAll($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля связи `OneToMany` или `ManyToMany`. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |
| `Bitrix\Main\SystemException` | Коллекция не загружена, а у объекта нет первичного ключа, например объект новый и не сохранен |

## Особенности

- Метод удаляет каждый объект коллекции так же, как [removeFrom](remove-from.md). Для связи `OneToMany` с правилом удаления по умолчанию [save](save.md) запишет `null` в ссылки объектов, для связи `ManyToMany` удалит записи промежуточной таблицы.
- Если свой класс объекта объявляет именованный метод, например `removeAllUnits`, метод `removeAll('UNITS')` вызывает его.

## Примеры

**Пример.** Код отвязывает от группы все единицы без предварительной загрузки коллекции. Блок `finally` удаляет временные таблицы:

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

class DemoGroupTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measure_groups';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('TITLE'))->configureRequired(),
            new OneToMany('UNITS', DemoUnitTable::class, 'GROUP'),
        ];
    }
}

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measure_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            (new IntegerField('GROUP_ID'))->configureNullable(),
            new Reference('GROUP', DemoGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID')),
        ];
    }
}

DemoGroupTable::getEntity()->createDbTable();
DemoUnitTable::getEntity()->createDbTable();

try
{
    $groupId = DemoGroupTable::add(['TITLE' => 'Mass'])->getId();
    DemoUnitTable::add(['CODE' => 'kg', 'GROUP_ID' => $groupId]);
    DemoUnitTable::add(['CODE' => 'g', 'GROUP_ID' => $groupId]);

    $group = DemoGroupTable::wakeUpObject($groupId);
    $group->removeAll('UNITS');
    $group->save();

    echo DemoUnitTable::getCount(['=GROUP_ID' => $groupId]);
}
finally
{
    $connection = Application::getConnection();
    $connection->dropTable(DemoUnitTable::getTableName());
    $connection->dropTable(DemoGroupTable::getTableName());
}
```

Код выведет `0`.

## Смотрите также

- [EntityObject::removeFrom](remove-from.md)
- [EntityObject::delete](delete.md)
- [Отношения между сущностями](../../../../../orm/entity-relations.md)
