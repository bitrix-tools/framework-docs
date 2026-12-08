---
title: Проверить, есть ли у поля значение EntityObject::has
description: Метод EntityObject::has проверяет, есть ли у поля объекта ORM значение — прочитанное из базы данных или несохраненное, включая null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::has` проверяет, есть ли у поля значение в объекте — прочитанное из базы данных или несохраненное. Метод считает значением и `null`. Это универсальная форма именованных методов вида `hasName`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function has($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля ORM-класса или runtime-поля запроса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если поле загружено из базы данных или изменено, иначе `false`. Для runtime-поля, которое запрос добавил в объект, метод возвращает `true`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет ни в ORM-классе, ни среди runtime-полей объекта |

## Особенности

- Проверка `isset($object['NAME'])` вызывает [offsetExists](offset-exists.md) и для значения `null` возвращает `false`, в отличие от `has`.
- Если свой класс объекта объявляет именованный метод, например `hasName`, метод `has('NAME')` вызывает его.

## Примеры

**Пример.** Код проверяет поля объекта, в котором `NAME` равно `null`, а `CODE` не загружено. Запроса к базе данных нет, поэтому таблица не нужна:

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

$unit = DemoUnitTable::wakeUpObject(['ID' => 7, 'NAME' => null]);

var_dump($unit->has('NAME'), isset($unit['NAME']), $unit->has('CODE'));
```

Код выведет:

```text
bool(true)
bool(false)
bool(false)
```

## Смотрите также

- [EntityObject::isFilled](is-filled.md)
- [EntityObject::isChanged](is-changed.md)
- [EntityObject::offsetExists](offset-exists.md)
