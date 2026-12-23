---
title: Загрузить значения полей из базы данных EntityObject::fill
description: Метод EntityObject::fill загружает из базы данных значения полей, которых еще нет в объекте ORM, одним запросом по первичному ключу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::fill` одним запросом по первичному ключу объекта загружает из базы данных значения полей, которых еще нет в объекте. Уже загруженные поля он не читает повторно.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function fill($fields = FieldTypeMask::ALL)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| fields | `int`, `string`, `array` | Задает поля для загрузки. По умолчанию — `FieldTypeMask::ALL`, все поля ORM-класса, включая связи |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

Значение `fields` бывает трех видов:

- число — маска типов полей из констант класса `Bitrix\Main\ORM\Fields\FieldTypeMask`, например `FieldTypeMask::SCALAR`,
- строка — имя одного поля,
- массив — имена полей, пустой массив загружает все поля.

## Возвращаемое значение

Если передать имя одного поля строкой или массивом из одного имени, метод возвращает значение этого поля. В остальных случаях метод возвращает `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | У объекта нет значения первичного ключа, например объект новый и не сохранен |
| `Bitrix\Main\SystemException` | Поля с переданным именем нет в ORM-классе. Сообщение начинается с `Unknown field definition` |

## Особенности

- Если все запрошенные поля уже загружены, метод не выполняет запрос.
- Загруженные значения становятся прочитанными из базы данных. Несохраненные изменения полей остаются в объекте.
- После загрузки метод отмечает коллекции связей `OneToMany` и [`ManyToMany`](../../fields/relations/many-to-many/index.md) загруженными, и [isFilled](is-filled.md) возвращает для них `true`.
- Именованный метод `fillName()` вызывает `fill(['NAME'])`. Метод `fill` не вызывает именованные методы своего класса объекта.

## Примеры

**Пример.** Код создает объект по ключу и загружает поля одно за другим. Блок `finally` удаляет временную таблицу:

```php
<?php
use Bitrix\Main\Application;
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

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram'])->getId();

    $unit = DemoUnitTable::wakeUpObject($id);
    echo $unit->fill('CODE') . ' ' . var_export($unit->isFilled('NAME'), true) . "\n";

    $unit->fill();
    echo $unit->getName();
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
kg false
Kilogram
```

## Смотрите также

- [EntityObject::wakeUp](wake-up.md)
- [EntityObject::isFilled](is-filled.md)
- [Объекты](../../../../../orm/objects.md#fill)
