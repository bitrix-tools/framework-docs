---
title: Получить значения полей массивом EntityObject::collectValues
description: Метод EntityObject::collectValues возвращает значения полей объекта ORM массивом. Можно выбрать прочитанные из базы данных или несохраненные значения и отфильтровать поля по типу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::collectValues` возвращает значения полей объекта массивом `поле => значение`. Параметры отбирают значения, прочитанные из базы данных, или несохраненные изменения и фильтруют поля по типу.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function collectValues($valuesType = Values::ALL, $fieldsMask = FieldTypeMask::ALL, $recursive = false)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| valuesType | `int` | Задает, какие значения вернуть, — константа класса `Bitrix\Main\ORM\Objectify\Values`. По умолчанию — `Values::ALL` |
| fieldsMask | `int` | Задает типы полей. Константа или сумма констант класса `Bitrix\Main\ORM\Fields\FieldTypeMask`, например `FieldTypeMask::SCALAR` для скалярных полей или `FieldTypeMask::RELATION` для связей. По умолчанию — `FieldTypeMask::ALL`, все поля |
| recursive | `bool` | Задает, превращать ли связанные объекты и коллекции в массивы тем же методом с теми же параметрами. По умолчанию — `false` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

Значения `valuesType`:

- `Values::ACTUAL` — значения, прочитанные из базы данных,
- `Values::CURRENT` — несохраненные изменения,
- `Values::ALL` — и те и другие, изменение заменяет прочитанное значение.

## Возвращаемое значение

Метод возвращает массив. Ключи — имена полей, как они заданы в `getMap` класса таблицы. В массив попадают только поля, у которых в объекте есть значение. Незагруженных полей в массиве нет.

Значение ссылки `Reference` — связанный объект, значение связи `OneToMany` или [`ManyToMany`](../../fields/relations/many-to-many/index.md) — коллекция [Collection](../collection/index.md). Если `recursive` равен `true`, метод возвращает вместо них массивы.

## Особенности

Метод не возвращает значения runtime-полей запроса. Для них используйте [get](get.md).

## Примеры

**Пример.** Код сохраняет объект, меняет поле `NAME` и получает значения тремя способами. Блок `finally` удаляет временную таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Objectify\Values;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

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
            (new StringField('NAME'))->configureNullable(),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $unit = DemoUnitTable::createObject();
    $unit->setCode('kg');
    $unit->setName('Kilo');
    $unit->save();

    $unit->setName('Kilogram');

    echo json_encode($unit->collectValues()) . "\n";
    echo json_encode($unit->collectValues(Values::ACTUAL)) . "\n";
    echo json_encode($unit->collectValues(Values::CURRENT));
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
{"ID":1,"CODE":"kg","NAME":"Kilogram"}
{"ID":1,"CODE":"kg","NAME":"Kilo"}
{"NAME":"Kilogram"}
```

## Смотрите также

- [EntityObject::get](get.md)
- [EntityObject::remindActual](remind-actual.md)
- [Объекты](../../../../../orm/objects.md)
