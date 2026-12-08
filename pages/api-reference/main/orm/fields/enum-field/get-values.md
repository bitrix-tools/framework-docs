---
title: Получить допустимые значения EnumField::getValues
description: Метод EnumField::getValues возвращает список допустимых значений поля, заданный методом configureValues или ключом values в конструкторе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EnumField::getValues` возвращает список допустимых значений поля. Список задает метод [configureValues](configure-values.md) или ключ `values` в конструкторе. По этому списку валидатор `EnumValidator` проверяет значение поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\EnumField`:

```php
public function getValues()
```

## Возвращаемое значение

Метод возвращает список в том виде, в котором его задали, с теми же ключами и типами значений. Если список не задан, метод возвращает `null`.

## Примеры

**Пример.** Код получает поле из ORM-класса и выводит допустимые значения, например для выпадающего списка в форме:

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

echo implode(', ', $field->getValues());
```

Код выведет `draft, active, archived`.

## Смотрите также

- [EnumField::configureValues](configure-values.md)
