---
title: Преобразовать значение для базы данных ArrayField::convertValueToDb
description: Метод ArrayField::convertValueToDb преобразует значение поля в экранированную строку в кавычках для SQL-запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::convertValueToDb` преобразует значение в строку для SQL-запроса. Метод экранирует значение средствами соединения и заключает его в одинарные кавычки. ORM вызывает метод, когда подставляет значение поля в условие фильтра.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function convertValueToDb($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает закодированное значение поля |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку SQL, например `'["kg"]'` для значения `["kg"]`.

Метод возвращает без изменений два значения:

- объект `Bitrix\Main\DB\SqlExpression`,
- `null`, если поле допускает `NULL`.

Для `null` в поле, которое не допускает `NULL`, метод возвращает пустую строку в кавычках `''`.

## Особенности

Метод не кодирует массив. В условие фильтра передавайте строку в формате поля. Для условия `null` у поля в формате PHP ORM сама передает в метод строку `N;` — подробнее на странице [getSerializationType](get-serialization-type.md).

## Примеры

**Пример.** Код экранирует строку с апострофом и строит запрос с фильтром по полю в формате PHP. Код не выполняет запрос:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\ArrayField;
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
            new ArrayField('TAGS'),
            (new ArrayField('OPTIONS'))->configureSerializationPhp()->configureNullable(),
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('TAGS');
echo $field->convertValueToDb("it's") . "\n";

$sql =
    DemoUnitTable::query()
        ->setSelect(['ID'])
        ->where('OPTIONS', null)
        ->getQuery()
;

echo substr($sql, strpos($sql, 'WHERE'));
```

Код выведет для MySQL:

```text
'it\'s'
WHERE `demo_unit`.`OPTIONS` = 'N;'
```

## Смотрите также

- [ArrayField::convertValueFromDb](convert-value-from-db.md)
- [ArrayField::getSerializationType](get-serialization-type.md)
- [ScalarField::configureNullable](../scalar-field/configure-nullable.md)
