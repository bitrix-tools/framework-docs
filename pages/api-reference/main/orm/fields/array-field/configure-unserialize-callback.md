---
title: Задать свою функцию декодирования ArrayField::configureUnserializeCallback
description: Метод ArrayField::configureUnserializeCallback задает функцию, которая декодирует строку из базы данных в массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::configureUnserializeCallback` задает функцию, которая декодирует строку из базы данных в массив. Тип формата поля становится `custom`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function configureUnserializeCallback($callback)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию декодирования. Функция получает непустую строку из колонки и возвращает значение поля |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Метод заменяет только функцию декодирования. Функция кодирования остается прежней, по умолчанию — [encodeJson](encode-json.md). Парную функцию задает метод [configureSerializeCallback](configure-serialize-callback.md).
- Функция не получает пустую строку. Для пустой строки метод [decode](decode.md) возвращает пустой массив без вызова функции.
- Вызов [configureSerializationJson](configure-serialization-json.md) или [configureSerializationPhp](configure-serialization-php.md) после метода заменяет функцию декодирования.

## Примеры

**Пример.** Функция декодирования разбивает строку по запятым. Код декодирует строку и пустую строку:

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
            (new ArrayField('CODES'))
                ->configureSerializeCallback(function ($value)
                {
                    return implode(',', $value);
                })
                ->configureUnserializeCallback(function ($value)
                {
                    return explode(',', $value);
                }),
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('CODES');

var_dump($field->decode('kg,g'), $field->decode(''));
```

Код выведет:

```text
array(2) {
  [0]=>
  string(2) "kg"
  [1]=>
  string(1) "g"
}
array(0) {
}
```

## Смотрите также

- [ArrayField::configureSerializeCallback](configure-serialize-callback.md)
- [ArrayField::decode](decode.md)
