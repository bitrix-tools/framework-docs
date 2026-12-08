---
title: Задать значение по умолчанию ScalarField::configureDefaultValue
description: Метод ScalarField::configureDefaultValue задает значение поля по умолчанию или функцию, которая его вычисляет. ORM подставляет значение при создании объекта записи и при add.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configureDefaultValue` задает значение поля по умолчанию. Вместо значения можно передать функцию. ORM вызывает ее каждый раз, когда нужно значение по умолчанию.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configureDefaultValue($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает значение по умолчанию или функцию, которая его вычисляет. Функция получает объект записи `Bitrix\Main\ORM\Objectify\EntityObject`. ORM не вызывает строку с именем функции, а считает ее обычным значением |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- ORM подставляет значение по умолчанию, когда создает объект записи — в `createObject`, через `new` и в `add`. Значение `null` ORM не подставляет.
- При `add` значение по умолчанию попадает в объект раньше данных из массива. Переданное значение поля заменяет значение по умолчанию. Функция при этом не видит значений других полей из массива `add`.
- Значение по умолчанию не попадает в SQL таблицы. Метод [Entity::createDbTable](../../entity/create-db-table.md) не создает у колонки `DEFAULT`.
- Значение возвращает метод [getDefaultValue](get-default-value.md).

## Примеры

**Пример.** Код задает полю `STATUS` постоянное значение по умолчанию, а полю `CODE` — функцию. Затем код добавляет запись без этих полей и читает ее. Блок `finally` удаляет таблицу:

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
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('STATUS'))->configureDefaultValue('draft'),
            (new StringField('CODE'))->configureDefaultValue(static function ()
            {
                return 'unit-' . date('Y');
            }),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add([])->getId();
    $row = DemoUnitTable::getRowById($id);

    echo $row['STATUS'] . ' ' . $row['CODE'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `draft unit-2026`. Год в значении `CODE` — текущий.

## Смотрите также

- [ScalarField::getDefaultValue](get-default-value.md)
- [DatetimeField::configureDefaultValueNow](../datetime-field/configure-default-value-now.md)
- [DataManager::createObject](../../data/data-manager/create-object.md)
