---
title: Декодировать строку JSON ArrayField::decodeJson
description: Метод ArrayField::decodeJson декодирует строку JSON в ассоциативный массив и выбрасывает ArgumentException для некорректного JSON.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::decodeJson` декодирует строку JSON методом [Json::decode](../../../web/json/decode.md). Метод [decode](decode.md) вызывает его в формате JSON.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function decodeJson($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку JSON |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает декодированное значение. Метод преобразует объект JSON в ассоциативный массив. Строка `null` дает `null`, число — число.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Строка — некорректный JSON. Сообщение начинается с `JSON error:` |

## Примеры

**Пример.** Код декодирует объект JSON и строку с ошибкой:

```php
<?php
use Bitrix\Main\ArgumentException;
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
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('TAGS');

var_export($field->decodeJson('{"unit":"kg","precision":2}'));
echo "\n";

try
{
    $field->decodeJson('{"unit":');
}
catch (ArgumentException $e)
{
    echo $e->getMessage();
}
```

Код выведет:

```text
array (
  'unit' => 'kg',
  'precision' => 2,
)
JSON error: Syntax error [4]
```

## Смотрите также

- [ArrayField::encodeJson](encode-json.md)
- [ArrayField::decode](decode.md)
- [Json::decode](../../../web/json/decode.md)
