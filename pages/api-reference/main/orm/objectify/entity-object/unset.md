---
title: Удалить значение поля из объекта EntityObject::unset
description: Метод EntityObject::unset удаляет из объекта ORM и несохраненное, и прочитанное из базы данных значение поля. Запись в базе данных не меняется.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::unset` удаляет из объекта значение поля — и несохраненное, и прочитанное из базы данных. Поле становится незагруженным. Запись в базе данных метод не меняет. Это универсальная форма именованных методов вида `unsetName`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function unset($fieldName)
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

- Метод не меняет состояние объекта.
- Метод [fill](fill.md) загрузит значение поля из базы данных снова.
- Если свой класс объекта объявляет именованный метод, например `unsetName`, метод `unset('NAME')` вызывает его.

## Примеры

**Пример.** Код удаляет из объекта значение поля `NAME`. Запроса к базе данных нет, поэтому таблица не нужна:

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
$unit->unset('NAME');

var_dump($unit->getName(), $unit->isFilled('NAME'), $unit->isChanged('NAME'));
```

Код выведет:

```text
NULL
bool(false)
bool(false)
```

## Смотрите также

- [EntityObject::reset](reset.md)
- [EntityObject::fill](fill.md)
- [EntityObject::offsetUnset](offset-unset.md)
