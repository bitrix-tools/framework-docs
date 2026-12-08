---
title: Привести значение для объекта ORM ArrayField::cast
description: Метод ArrayField::cast приводит значение поля к массиву. Метод сохраняет null в поле с NULL и возвращает объект SqlExpression без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::cast` готовит значение, которое ORM записывает в объект при вызове сеттера и при заполнении объекта из выборки. У поля `ArrayField` метод приводит значение к массиву.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function cast($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает значение поля |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение по правилам:

- `null` в поле с [configureNullable](../scalar-field/configure-nullable.md) — `null`,
- объект `Bitrix\Main\DB\SqlExpression` — без изменений,
- другое значение — результат приведения `(array)`.

Например, строка `'kg'` дает `['kg']`, а `null` в поле без `NULL` — пустой массив.

## Примеры

**Пример.** Код записывает строку и `null` в поле без `NULL`, `null` — в поле с `NULL` и выводит значения после приведения:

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
            (new ArrayField('OPTIONS'))->configureNullable(),
        ];
    }
}

$unit = DemoUnitTable::createObject();

$unit->setTags('kg');
var_export($unit->getTags());
echo "\n";

$unit->setTags(null);
var_export($unit->getTags());
echo "\n";

$unit->setOptions(null);
var_export($unit->getOptions());
```

Код выведет:

```text
array (
  0 => 'kg',
)
array (
)
NULL
```

## Смотрите также

- [ArrayField::convertValueToDb](convert-value-to-db.md)
- [ScalarField::configureNullable](../scalar-field/configure-nullable.md)
