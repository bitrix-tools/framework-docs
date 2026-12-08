---
title: Проверить, отмечено ли поле как первичный ключ ScalarField::isPrimary
description: Метод ScalarField::isPrimary проверяет, входит ли поле в первичный ключ ORM-класса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::isPrimary` проверяет, входит ли поле в первичный ключ. Отметку ставит метод [configurePrimary](configure-primary.md) или ключ `primary` в массиве `parameters` конструктора.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function isPrimary()
```

## Возвращаемое значение

Метод возвращает `true`, если поле входит в первичный ключ, и `false`, если нет.

## Примеры

**Пример.** Код перебирает поля таблицы и выводит поля первичного ключа. Ключ составной, поэтому полей два. Таблицу код не создает:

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
            (new StringField('CODE'))->configurePrimary(),
            (new StringField('LANG'))->configurePrimary(),
            new StringField('NAME'),
            new IntegerField('SORT'),
        ];
    }
}

foreach (DemoUnitTable::getEntity()->getScalarFields() as $field)
{
    if ($field->isPrimary())
    {
        echo $field->getName() . "\n";
    }
}
```

Код выведет:

```text
CODE
LANG
```

## Смотрите также

- [ScalarField::configurePrimary](configure-primary.md)
- [Entity::getPrimaryArray](../../entity/get-primary-array.md)
