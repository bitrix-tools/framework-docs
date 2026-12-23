---
title: Проверить, загружено ли поле EntityObject::isFilled
description: Метод EntityObject::isFilled проверяет, есть ли у поля объекта ORM значение, прочитанное из базы данных. Для связей проверяет, загружена ли коллекция.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::isFilled` проверяет, есть ли у поля значение, прочитанное из базы данных. Метод не учитывает несохраненное значение. Это универсальная форма именованных методов вида `isNameFilled`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function isFilled($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля ORM-класса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если у поля есть прочитанное значение, в том числе `null`, иначе `false`.

Для связей `OneToMany` и [`ManyToMany`](../../fields/relations/many-to-many/index.md) метод возвращает `true`, только если коллекция загружена полностью — выборкой или методом [fill](fill.md). Если объекты добавили в коллекцию методом [addTo](add-to.md), метод не считает ее загруженной.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |

## Особенности

Если свой класс объекта объявляет именованный метод, например `isNameFilled`, метод `isFilled('NAME')` вызывает его.

## Примеры

**Пример.** Код проверяет загруженное поле, незагруженное поле и поле с несохраненным значением. Запроса к базе данных нет, поэтому таблица не нужна:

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

$unit = DemoUnitTable::wakeUpObject(['ID' => 7, 'CODE' => 'kg']);
$unit->setName('Kilogram');

var_dump($unit->isFilled('CODE'), $unit->isFilled('NAME'), $unit->has('NAME'));
```

Код выведет:

```text
bool(true)
bool(false)
bool(true)
```

## Смотрите также

- [EntityObject::fill](fill.md)
- [EntityObject::has](has.md)
- [EntityObject::isChanged](is-changed.md)
