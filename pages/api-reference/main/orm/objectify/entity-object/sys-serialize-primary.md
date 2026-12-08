---
title: Преобразовать первичный ключ в строку EntityObject::sysSerializePrimary
description: Статический метод EntityObject::sysSerializePrimary переводит значения первичного ключа в строку — значение поля или JSON-массив значений составного ключа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `EntityObject::sysSerializePrimary` переводит значения первичного ключа ORM-класса в одну строку. Объект для этого не нужен — достаточно массива значений и объекта `Entity`.

Ядро вызывает метод само:

- [sysGetPrimaryAsString](sys-get-primary-as-string.md) — для свойства `primaryAsString` объекта,
- [DataManager::delete](../../data/data-manager/delete.md) — чтобы найти объект, который передал себя через [DataManager::setCurrentDeletingObject](../../data/data-manager/set-current-deleting-object.md).

В коде приложения метод строит строковый ключ записи по массиву, например чтобы сравнить его со свойством `primaryAsString` объекта.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public static function sysSerializePrimary($primary, $entity)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `array` | Задает значения первичного ключа, например `['ID' => 5]` |
| entity\* | `Bitrix\Main\ORM\Entity` | Задает объект [Entity](../../entity/index.md). По нему метод определяет, составной ли ключ |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает строку:

- для ключа из одного поля — первое значение массива, приведенное к строке,
- для составного ключа — JSON-массив значений без имен полей, например `[1,2]`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Значения составного ключа нельзя закодировать в JSON |

## Особенности

Метод не сверяет имена полей с объектом `Entity` и берет значения в порядке массива. Для составного ключа передавайте значения в порядке [Entity::getPrimaryArray](../../entity/get-primary-array.md), иначе строка не совпадет с `primaryAsString` объекта.

## Примеры

**Пример.** Код строит строковые ключи для простого и составного первичного ключа. Метод работает только с описанием ORM-класса, поэтому таблица `demo_api_measure_rates` не нужна:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\FloatField;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Objectify\EntityObject;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMeasureRateTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measure_rates';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('FROM_ID'))->configurePrimary(),
            (new IntegerField('TO_ID'))->configurePrimary(),
            new FloatField('RATE'),
        ];
    }
}

$rateEntity = DemoMeasureRateTable::getEntity();

echo EntityObject::sysSerializePrimary(['LID' => 'en'], LanguageTable::getEntity()) . ' '
    . EntityObject::sysSerializePrimary(['FROM_ID' => 1, 'TO_ID' => 2], $rateEntity) . ' '
    . EntityObject::sysSerializePrimary(['TO_ID' => 2, 'FROM_ID' => 1], $rateEntity);
```

Код выведет `en [1,2] [2,1]`.

## Смотрите также

- [EntityObject::sysGetPrimaryAsString](sys-get-primary-as-string.md)
- [Entity::getPrimaryArray](../../entity/get-primary-array.md)
