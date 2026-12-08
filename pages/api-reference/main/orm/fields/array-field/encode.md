---
title: Закодировать значение ArrayField::encode
description: Метод ArrayField::encode кодирует значение поля в строку функцией текущего формата — JSON, PHP serialize или своей функцией.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::encode` кодирует значение поля в строку функцией текущего формата. Конструктор поля добавляет метод модификатором сохранения, поэтому ORM вызывает его при добавлении и изменении записи.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function encode($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `array` | Задает значение поля |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает результат функции кодирования:

- [encodeJson](encode-json.md) — для формата по умолчанию и после [configureSerializationJson](configure-serialization-json.md),
- [encodePhp](encode-php.md) — после [configureSerializationPhp](configure-serialization-php.md),
- функции из [configureSerializeCallback](configure-serialize-callback.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поле в формате JSON, и функция `json_encode` вернула ошибку, например для строки с некорректным UTF-8 |

## Примеры

**Пример.** Код кодирует один массив тремя полями с разными форматами:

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
            (new ArrayField('OPTIONS'))->configureSerializationPhp(),
            (new ArrayField('CODES'))->configureSerializeCallback(function ($value)
            {
                return implode(',', $value);
            }),
        ];
    }
}

$entity = DemoUnitTable::getEntity();
$value = ['kg', 'g'];

echo $entity->getField('TAGS')->encode($value) . "\n";
echo $entity->getField('OPTIONS')->encode($value) . "\n";
echo $entity->getField('CODES')->encode($value);
```

Код выведет:

```text
["kg","g"]
a:2:{i:0;s:2:"kg";i:1;s:1:"g";}
kg,g
```

## Смотрите также

- [ArrayField::decode](decode.md)
- [DataManager::add](../../data/data-manager/add.md)
