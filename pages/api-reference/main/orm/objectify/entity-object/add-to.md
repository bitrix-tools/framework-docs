---
title: Добавить объект в связь EntityObject::addTo
description: Метод EntityObject::addTo добавляет объект ORM в коллекцию связи OneToMany или ManyToMany. Метод save записывает изменения в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::addTo` добавляет объект связанного ORM-класса в коллекцию связи `OneToMany` или [`ManyToMany`](../../fields/relations/many-to-many/index.md). Метод [save](save.md) записывает изменение в базу данных. Это универсальная форма именованных методов вида `addToUnits`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function addTo($fieldName, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля связи `OneToMany` или `ManyToMany`. Регистр не важен |
| value\* | `EntityObject` | Задает объект связанного ORM-класса |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |
| `Bitrix\Main\ArgumentException` | Объект `value` не относится к связанному ORM-классу |
| `TypeError` | Значение `value` не объект |
| `Error` | Поле не связь, например скалярное поле |

## Особенности

- Если коллекции связи в объекте нет, метод создает пустую коллекцию и не загружает ее из базы данных.
- Для связи `OneToMany` метод сразу записывает текущий объект в ссылку добавленного объекта, например в поле `GROUP`. Если текущий объект новый, его ключ попадет в добавленный объект после сохранения.
- Для связи `ManyToMany` метод [save](save.md) добавит запись в промежуточную таблицу.
- Метод переводит объект из `State::ACTUAL` в `State::CHANGED`.
- Если свой класс объекта объявляет именованный метод, например `addToUnits`, метод `addTo('UNITS', $object)` вызывает его.

## Примеры

**Пример.** Код создает группу единиц измерения, добавляет в нее две единицы и сохраняет группу. Метод `save` группы сохраняет и единицы. Блок `finally` удаляет временные таблицы:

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
    $group = DemoGroupTable::createObject();
    $group->setTitle('Mass');

    foreach (['kg', 'g'] as $code)
    {
        $unit = DemoUnitTable::createObject();
        $unit->setCode($code);
        $group->addTo('UNITS', $unit);
    }

    $group->save();

    $rows = DemoUnitTable::getList(['select' => ['CODE', 'GROUP_ID']])->fetchAll();
    echo json_encode($rows);
}
finally
{
    $connection = Application::getConnection();
    $connection->dropTable(DemoUnitTable::getTableName());
    $connection->dropTable(DemoGroupTable::getTableName());
}
```

Код выведет `[{"CODE":"kg","GROUP_ID":"1"},{"CODE":"g","GROUP_ID":"1"}]`.

## Смотрите также

- [EntityObject::removeFrom](remove-from.md)
- [EntityObject::removeAll](remove-all.md)
- [Collection](../collection/index.md)
- [Отношения между сущностями](../../../../../orm/entity-relations.md)
