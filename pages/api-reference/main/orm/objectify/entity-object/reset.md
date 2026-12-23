---
title: Отменить изменение поля EntityObject::reset
description: Метод EntityObject::reset удаляет несохраненное значение поля объекта ORM. Для связей OneToMany и ManyToMany метод отменяет изменения коллекции.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::reset` удаляет несохраненное значение поля. После вызова поле снова возвращает значение, прочитанное из базы данных. Это универсальная форма именованных методов вида `resetName`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function reset($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля ORM-класса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает сам объект.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |

## Особенности

- Метод не возвращает объект в состояние `State::ACTUAL`. Если поле изменили, объект остается в `State::CHANGED`. Метод [save](save.md) такого объекта ничего не запишет в поля записи и переведет объект в `State::ACTUAL`.
- Для связей `OneToMany` и [`ManyToMany`](../../fields/relations/many-to-many/index.md) метод отменяет изменения коллекции. Объекты, которые добавил [addTo](add-to.md), уходят из коллекции, а объекты, которые удалил [removeFrom](remove-from.md), возвращаются. Метод не восстанавливает значения, которые [removeFrom](remove-from.md) записал в ссылку удаленного объекта.
- Если свой класс объекта объявляет именованный метод, например `resetName`, метод `reset('NAME')` вызывает его.

## Примеры

**Пример.** Код меняет поле объекта и отменяет изменение. Запроса к базе данных нет, поэтому таблица не нужна:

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

$unit = DemoUnitTable::wakeUpObject(['ID' => 7, 'NAME' => 'Kilo']);
$unit->setName('Kilogram');
$unit->reset('NAME');

echo $unit->getName() . ' ' . var_export($unit->isChanged('NAME'), true) . ' ' . $unit->state;
```

Код выведет `Kilo false 2`.

## Смотрите также

- [EntityObject::set](set.md)
- [EntityObject::unset](unset.md)
- [EntityObject::remindActual](remind-actual.md)
