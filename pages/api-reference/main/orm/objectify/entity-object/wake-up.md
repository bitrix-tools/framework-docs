---
title: Создать объект существующей записи EntityObject::wakeUp
description: Статический метод EntityObject::wakeUp создает объект ORM существующей записи из первичного ключа или массива значений без запроса к базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `EntityObject::wakeUp` создает объект записи, которая уже есть в базе данных. Метод берет первичный ключ и значения полей из аргумента и не выполняет запрос.

Вызывайте `wakeUp` у класса объекта ORM-класса. Имя этого класса возвращает [DataManager::getObjectClass](../../data/data-manager/get-object-class.md). [DataManager::wakeUpObject](../../data/data-manager/wake-up-object.md) делает то же самое без имени класса.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public static function wakeUp($row)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| row\* | `mixed` | Задает первичный ключ, например `7`, или массив значений полей с первичным ключом, например `['ID' => 7, 'CODE' => 'kg']` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

Для связи `Reference` в массиве передают ключ или массив значений связанной записи. Готовый объект другого ORM-класса метод не использует и создает новый. Для связей `OneToMany` и [`ManyToMany`](../../fields/relations/many-to-many/index.md) можно передать готовую коллекцию.

## Возвращаемое значение

Метод возвращает объект класса, у которого его вызвали, в состоянии `State::ACTUAL`. Переданные значения становятся прочитанными из базы данных, метод приводит их к типу поля. Поля, которых нет в аргументе, остаются незагруженными. Метод [fill](fill.md) загружает их.

Метод превращает значения связей в объекты. Для ссылки `Reference` метод вызывает `wakeUp` класса связанного объекта, для связей `OneToMany` и `ManyToMany` — `wakeUp` класса коллекции.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Передано одно значение, а первичный ключ ORM-класса составной |
| `Bitrix\Main\ArgumentException` | В массиве нет поля первичного ключа или его значение `null` |
| `Bitrix\Main\ArgumentException` | В массиве есть поле, которого нет в ORM-классе |

## Особенности

- Метод не проверяет, что запись существует. Метод [save](save.md) такого объекта выполнит `UPDATE` и не добавит запись.
- Вызов у абстрактного класса `EntityObject` не работает, нужен класс объекта ORM-класса.

## Примеры

**Пример.** Код создает объект записи с ключом `7` из массива. Запроса к базе данных нет, поэтому таблица не нужна:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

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

$objectClass = DemoUnitTable::getObjectClass();
$unit = $objectClass::wakeUp(['ID' => '7', 'CODE' => 'kg']);

var_dump($unit->getId(), $unit->state, $unit->isFilled('CODE'), $unit->isFilled('NAME'));
```

Код выведет:

```text
int(7)
int(1)
bool(true)
bool(false)
```

## Смотрите также

- [DataManager::wakeUpObject](../../data/data-manager/wake-up-object.md)
- [EntityObject::fill](fill.md)
- [Объекты](../../../../../orm/objects.md)
