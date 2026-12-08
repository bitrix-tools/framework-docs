---
title: Проверить поле как элемент массива EntityObject::offsetExists
description: Метод EntityObject::offsetExists реализует ArrayAccess. Вызов isset($object['FIELD']) проверяет, что у поля объекта ORM есть значение и оно не null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::offsetExists` реализует метод интерфейса `ArrayAccess`. PHP вызывает его для `isset($object['NAME'])` и `empty($object['NAME'])`. Метод проверяет, что у поля есть значение в объекте и оно не `null`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function offsetExists($offset): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `string` | Задает имя поля ORM-класса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если поле загружено или изменено и его значение не `null`, иначе `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе. Исключение возникает и для runtime-поля, которое запрос добавил в объект |

## Особенности

В отличие от [has](has.md), метод возвращает `false` для поля со значением `null`.

## Примеры

**Пример.** Код проверяет поля объекта через `isset`. Запроса к базе данных нет, поэтому таблица не нужна:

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

$unit = DemoUnitTable::wakeUpObject(['ID' => 7, 'CODE' => 'kg', 'NAME' => null]);

var_dump(isset($unit['code']), isset($unit['NAME']), $unit->has('NAME'));
```

Код выведет:

```text
bool(true)
bool(false)
bool(true)
```

## Смотрите также

- [EntityObject::offsetGet](offset-get.md)
- [EntityObject::has](has.md)
- [Объекты](../../../../../orm/objects.md)
