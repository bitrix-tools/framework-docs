---
title: Создать поле обратной связи OneToMany::__construct
description: Конструктор OneToMany создает поле связи «один ко многим» с именем, связанным ORM-классом и именем поля Reference в нем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `OneToMany::__construct` создает поле обратной связи. Поле создают в методе `getMap` ORM-класса на стороне «один».

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\OneToMany`:

```php
public function __construct($name, $referenceEntity, $referenceName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя поля связи, например `UNITS` |
| referenceEntity\* | `string`, `Bitrix\Main\ORM\Entity` | Задает связанный ORM-класс — имя класса, например `DemoUnitTable::class`, или объект `Entity`. Ведущая обратная косая черта и окончание `Table` в имени необязательны |
| referenceName\* | `string` | Задает имя поля [Reference](../reference/index.md) в связанном ORM-классе, которое указывает на текущий ORM-класс, например `GROUP` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Параметр `name` пустой |

## Особенности

Конструктор не проверяет связанный ORM-класс и поле `referenceName`. PHP загружает связанный ORM-класс при первом обращении к связи, например в запросе или в методе [getRefField](get-ref-field.md). Ошибка в имени класса или поля проявится тогда же.

Если передать имя класса, конструктор сохраняет его в виде `\DemoUnit` — добавляет обратную косую черту в начало и убирает окончание `Table`. Метод `getRefEntityName` возвращает это имя.

## Примеры

**Пример.** Код описывает два ORM-класса — группы единиц измерения и единицы. Поле `GROUP` единицы ссылается на группу, поле `UNITS` группы — на единицы через поле `GROUP`. Код создает временные таблицы, добавляет группу с двумя единицами, выбирает единицы через поле `UNITS` и удаляет таблицы в блоке `finally`:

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

class DemoUnitGroupTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_unit_groups';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('NAME'),
            new OneToMany('UNITS', DemoUnitTable::class, 'GROUP'),
        ];
    }
}

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('CODE'),
            new IntegerField('GROUP_ID'),
            new Reference('GROUP', DemoUnitGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID')),
        ];
    }
}

$connection = Application::getConnection();

DemoUnitGroupTable::getEntity()->createDbTable();
DemoUnitTable::getEntity()->createDbTable();

try
{
    $groupId = DemoUnitGroupTable::add(['NAME' => 'Weight'])->getId();
    DemoUnitTable::add(['CODE' => 'kg', 'GROUP_ID' => $groupId]);
    DemoUnitTable::add(['CODE' => 'g', 'GROUP_ID' => $groupId]);

    $group = DemoUnitGroupTable::getByPrimary($groupId, ['select' => ['NAME', 'UNITS']])->fetchObject();

    foreach ($group->getUnits() as $unit)
    {
        echo $group->getName() . ': ' . $unit->getCode() . PHP_EOL;
    }
}
finally
{
    $connection->dropTable(DemoUnitTable::getTableName());
    $connection->dropTable(DemoUnitGroupTable::getTableName());
}
```

Код выведет `Weight: kg` и `Weight: g`.

## Смотрите также

- [Reference::__construct](../reference/construct.md)
- [OneToMany::getRefField](get-ref-field.md)
