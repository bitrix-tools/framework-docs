---
title: Удалить объект из связи EntityObject::removeFrom
description: Метод EntityObject::removeFrom удаляет объект ORM из коллекции связи OneToMany или ManyToMany. Метод save записывает изменения в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::removeFrom` удаляет объект связанного ORM-класса из коллекции связи `OneToMany` или [`ManyToMany`](../../fields/relations/many-to-many/index.md). Метод [save](save.md) записывает изменение в базу данных. Это универсальная форма именованных методов вида `removeFromUnits`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function removeFrom($fieldName, $value)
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

- Метод не загружает коллекцию из базы данных. Если коллекции в объекте нет, метод создает пустую.
- Для связи `OneToMany` результат зависит от правила удаления, которое задает `configureCascadeDeletePolicy`:
  - при любом правиле, кроме `CascadePolicy::FOLLOW`, метод записывает `null` в ссылку отвязанного объекта, а [save](save.md) сохраняет его. Так работают и правило по умолчанию `SET_NULL`, и `NO_ACTION`,
  - с правилом `CascadePolicy::FOLLOW` метод `save` удалит запись отвязанного объекта.
- Для связи `ManyToMany` метод [save](save.md) удалит запись промежуточной таблицы.
- Метод переводит объект из `State::ACTUAL` в `State::CHANGED`.
- Если свой класс объекта объявляет именованный метод, например `removeFromUnits`, метод `removeFrom('UNITS', $object)` вызывает его.

## Примеры

**Пример.** Код загружает единицы группы, удаляет первую из связи и сохраняет группу. Блок `finally` удаляет временные таблицы:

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
    $group->fill('UNITS');

    $first = $group->getUnits()->getAll()[0];
    $group->removeFrom('UNITS', $first);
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

Код выведет `[{"CODE":"kg","GROUP_ID":null},{"CODE":"g","GROUP_ID":"1"}]`.

## Смотрите также

- [EntityObject::addTo](add-to.md)
- [EntityObject::removeAll](remove-all.md)
- [EntityObject::reset](reset.md)
- [Отношения между сущностями](../../../../../orm/entity-relations.md)
