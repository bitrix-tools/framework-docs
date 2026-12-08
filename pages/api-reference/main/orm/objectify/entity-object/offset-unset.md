---
title: Удалить поле как элемент массива EntityObject::offsetUnset
description: Метод EntityObject::offsetUnset реализует ArrayAccess. Вызов unset($object['FIELD']) удаляет значение поля из объекта ORM, как метод unset.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::offsetUnset` реализует метод интерфейса `ArrayAccess`. PHP вызывает его для `unset($object['NAME'])`. Метод удаляет из объекта значение поля через [unset](unset.md) и не меняет запись в базе данных.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function offsetUnset($offset): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `string` | Задает имя поля ORM-класса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |

## Примеры

**Пример.** Код удаляет из объекта значение поля `NAME` через синтаксис массива. Запроса к базе данных нет, поэтому таблица не нужна:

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

$unit = DemoUnitTable::wakeUpObject(['ID' => 7, 'CODE' => 'kg', 'NAME' => 'Kilogram']);
unset($unit['NAME']);

var_dump($unit->isFilled('NAME'), $unit['CODE']);
```

Код выведет:

```text
bool(false)
string(2) "kg"
```

## Смотрите также

- [EntityObject::unset](unset.md)
- [EntityObject::offsetSet](offset-set.md)
