---
title: Проверить, отмечено ли поле как обязательное ScalarField::isRequired
description: Метод ScalarField::isRequired проверяет, обязательно ли поле. Обязательные поля проверяет DataManager::checkFields при add и update.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::isRequired` проверяет, обязательно ли поле. Отметку ставит метод [configureRequired](configure-required.md) или ключ `required` в массиве `parameters` конструктора. По этой отметке метод [DataManager::checkFields](../../data/data-manager/check-fields.md) проверяет значения при `add` и `update`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function isRequired()
```

## Возвращаемое значение

Метод возвращает `true`, если поле обязательно, и `false`, если нет.

## Примеры

**Пример.** Код выводит обязательные поля таблицы. Таблицу код не создает:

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
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            (new StringField('NAME'))->configureRequired(),
            new StringField('NOTE'),
        ];
    }
}

foreach (DemoUnitTable::getEntity()->getScalarFields() as $field)
{
    if ($field->isRequired())
    {
        echo $field->getName() . "\n";
    }
}
```

Код выведет:

```text
CODE
NAME
```

## Смотрите также

- [ScalarField::configureRequired](configure-required.md)
- [ScalarField::isValueEmpty](is-value-empty.md)
