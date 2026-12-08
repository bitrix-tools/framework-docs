---
title: Привести значение для объекта ORM EnumField::cast
description: Метод EnumField::cast возвращает значение без изменений. Поле не приводит значение к строке и не сверяет его со списком допустимых значений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EnumField::cast` готовит значение, которое ORM записывает в объект при вызове сеттера и при заполнении объекта из выборки. У поля `EnumField` метод возвращает значение без изменений.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\EnumField`:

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

Метод возвращает переданное значение. Метод не приводит значение к строке и возвращает объект `Bitrix\Main\DB\SqlExpression` и `null` как есть.

## Особенности

Метод не сверяет значение со списком допустимых значений. Сеттер объекта ORM принимает любое значение, а валидатор `EnumValidator` проверяет значение при сохранении объекта.

## Примеры

**Пример.** Код записывает в объект ORM число и значение не из списка. Объект хранит оба значения без изменений:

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
            (new EnumField('LEVEL'))->configureValues(['1', '2', '3']),
        ];
    }
}

$unit = DemoUnitTable::createObject();
$unit->setLevel(2);
$unit->setStatus('deleted');

var_dump($unit->getLevel(), $unit->getStatus());
```

Код выведет:

```text
int(2)
string(7) "deleted"
```

## Смотрите также

- [EnumField::convertValueFromDb](convert-value-from-db.md)
- [EnumField::configureValues](configure-values.md)
