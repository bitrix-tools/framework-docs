---
title: Преобразовать значение для базы данных EnumField::convertValueToDb
description: Метод EnumField::convertValueToDb превращает значение поля в экранированную строку в кавычках для SQL-запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EnumField::convertValueToDb` превращает значение поля в строку для SQL-запроса. Метод экранирует значение средствами соединения и заключает его в одинарные кавычки. ORM вызывает метод, когда подставляет значение поля в условие фильтра.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\EnumField`:

```php
public function convertValueToDb($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает значение поля |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку SQL, например `'active'` для значения `active`.

Метод возвращает без изменений два значения:

- объект `Bitrix\Main\DB\SqlExpression`,
- `null`, если поле допускает `NULL`.

Для `null` в поле, которое не допускает `NULL`, метод возвращает пустую строку в кавычках `''`.

## Особенности

Метод не сверяет значение со списком допустимых значений. Валидатор `EnumValidator` проверяет значение при добавлении и изменении записи.

## Примеры

**Пример.** Код строит запрос с фильтром по полю и выводит условие `WHERE` без выполнения запроса. Метод экранирует значение с апострофом:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\EnumField;
use Bitrix\Main\ORM\Fields\IntegerField;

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
            (new EnumField('STATUS'))->configureValues(['draft', 'active', 'archived']),
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('STATUS');
echo $field->convertValueToDb("it's") . "\n";

$sql =
    DemoUnitTable::query()
        ->setSelect(['ID'])
        ->where('STATUS', 'active')
        ->getQuery()
;

echo substr($sql, strpos($sql, 'WHERE'));
```

Код выведет для MySQL:

```text
'it\'s'
WHERE `demo_unit`.`STATUS` = 'active'
```

## Смотрите также

- [EnumField::convertValueFromDb](convert-value-from-db.md)
- [ScalarField::configureNullable](../scalar-field/configure-nullable.md)
