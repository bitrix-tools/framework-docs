---
title: Получить первичный ключ строкой EntityObject::sysGetPrimaryAsString
description: Метод EntityObject::sysGetPrimaryAsString возвращает первичный ключ объекта строкой — значение поля или JSON-массив значений составного ключа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::sysGetPrimaryAsString` возвращает первичный ключ объекта одной строкой. Строку можно использовать как ключ массива, например чтобы собрать объекты разных записей без повторов.

Ядро вызывает метод само, когда код читает свойство `$object->primaryAsString`. В коде приложения свойство и метод равнозначны.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function sysGetPrimaryAsString()
```

## Возвращаемое значение

Метод передает ключ из [sysGetPrimary](sys-get-primary.md) в статический метод [sysSerializePrimary](sys-serialize-primary.md) и возвращает строку:

- для ключа из одного поля — значение поля, приведенное к строке, например `5`,
- для составного ключа — JSON-массив значений без имен полей, например `[1,2]`.

Если у ключа из одного поля нет значения, метод вернет пустую строку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Значения составного ключа нельзя закодировать в JSON |

## Примеры

**Пример.** Код получает строковый ключ языка и объекта с составным ключом. Объект существует только в памяти, поэтому таблица `demo_api_measure_rates` не нужна:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\FloatField;
use Bitrix\Main\ORM\Fields\IntegerField;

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

$language =
    LanguageTable::getByPrimary('en')
        ->fetchObject()
;
$rate = DemoMeasureRateTable::wakeUpObject(['FROM_ID' => 1, 'TO_ID' => 2]);

echo $language->sysGetPrimaryAsString() . ' ' . $rate->sysGetPrimaryAsString();
```

Код выведет `en [1,2]`.

## Смотрите также

- [EntityObject::sysGetPrimary](sys-get-primary.md)
- [EntityObject::sysSerializePrimary](sys-serialize-primary.md)
