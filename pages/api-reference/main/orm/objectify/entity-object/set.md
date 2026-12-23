---
title: Задать значение поля EntityObject::set
description: Метод EntityObject::set задает значение поля объекта ORM по имени, приводит его к типу поля и переводит объект в состояние CHANGED.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::set` задает значение поля объекта по имени. Это универсальная форма именованных методов `setName`, `setCode` и других. Значение хранится в объекте, пока метод [save](save.md) не запишет его в базу данных.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function set($fieldName, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля ORM-класса. Регистр не важен |
| value\* | `mixed` | Задает значение поля. Для ссылки `Reference` — объект связанного ORM-класса или `null`. Объект `Bitrix\Main\DB\SqlExpression` ORM записывает как SQL-выражение |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает сам объект, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |
| `Bitrix\Main\ArgumentException` | Для ссылки `Reference` передали объект другого ORM-класса или непустое значение, но не объект. Значения `null`, `0`, `false` и пустую строку метод принимает |
| `Bitrix\Main\SystemException` | Поле входит в первичный ключ, а объект уже сохранен или создан из существующей записи |
| `Bitrix\Main\SystemException` | Поле — выражение `ExpressionField` или runtime-поле запроса |
| `Bitrix\Main\SystemException` | Поле — связь `OneToMany` или [`ManyToMany`](../../fields/relations/many-to-many/index.md). Для них используйте [addTo](add-to.md) и [removeFrom](remove-from.md) |

## Особенности

- Метод приводит значение к типу поля, например строку `'12'` к числу для `IntegerField`. Объект `SqlExpression` метод не приводит.
- Если новое значение совпадает с прочитанным из базы данных, метод отменяет несохраненное изменение поля, а состояние объекта не меняется.
- Первое изменение переводит объект из `State::ACTUAL` в `State::CHANGED`.
- Для ссылки `Reference` метод заполняет и поля, через которые связь задана в `Join::on`, например `GROUP_ID` значением `ID` связанного объекта. Если связанный объект новый и ORM заполняет его ключ автоматически, поле получит значение после сохранения связанного объекта.
- Если свой класс объекта объявляет именованный метод, например `setName`, метод `set('NAME', $value)` вызывает его.

## Примеры

**Пример.** Код создает объект записи с ключом `7` и меняет поля. Запроса к базе данных нет, поэтому таблица не нужна:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\SystemException;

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

$unit->set('CODE', 'kg');
echo $unit->state . "\n";

$unit->set('NAME', 'Kilogram')->set('CODE', 'KG');
echo $unit->state . ' ' . json_encode($unit->collectValues()) . "\n";

try
{
    $unit->set('ID', 8);
}
catch (SystemException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
1
2 {"ID":7,"CODE":"KG","NAME":"Kilogram"}
Setting value for Primary `ID` in `EO_DemoUnit` is not allowed, it is read-only field
```

## Смотрите также

- [EntityObject::get](get.md)
- [EntityObject::reset](reset.md)
- [EntityObject::save](save.md)
- [EntityObject::offsetSet](offset-set.md)
