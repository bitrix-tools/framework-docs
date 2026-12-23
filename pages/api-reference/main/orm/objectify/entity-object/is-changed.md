---
title: Проверить, изменено ли поле EntityObject::isChanged
description: Метод EntityObject::isChanged проверяет, есть ли у поля объекта ORM несохраненное значение. Для связей проверяет, изменена ли коллекция.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::isChanged` проверяет, есть ли у поля несохраненное значение. Это универсальная форма именованных методов вида `isNameChanged`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function isChanged($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля ORM-класса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если у поля есть несохраненное значение, иначе `false`.

Для связей `OneToMany` и [`ManyToMany`](../../fields/relations/many-to-many/index.md) метод возвращает `true`, если в коллекцию добавляли или из нее удаляли объекты после загрузки или последнего сохранения. Для поля [`ObjectField`](../../fields/object-field/index.md) метод сравнивает закодированные несохраненное и прочитанное значения.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |

## Особенности

- Если [set](set.md) задает значение, равное прочитанному из базы данных, `set` отменяет изменение, и метод возвращает `false`.
- После успешного [save](save.md) метод возвращает `false`. Исключение — поля со значением `SqlExpression` и ссылки на несохраненный объект. Их значения остаются несохраненными.
- Если свой класс объекта объявляет именованный метод, например `isNameChanged`, метод `isChanged('NAME')` вызывает его.

## Примеры

**Пример.** Код задает полю `CODE` прежнее значение, а затем новое. Запроса к базе данных нет, поэтому таблица не нужна:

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

$unit->setCode('kg');
var_dump($unit->isChanged('CODE'));

$unit->setCode('g');
var_dump($unit->isChanged('CODE'));
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [EntityObject::isFilled](is-filled.md)
- [EntityObject::reset](reset.md)
- [EntityObject::remindActual](remind-actual.md)
