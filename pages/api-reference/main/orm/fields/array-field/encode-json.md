---
title: Закодировать значение в JSON ArrayField::encodeJson
description: Метод ArrayField::encodeJson кодирует значение в строку JSON без флагов по умолчанию класса Json.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::encodeJson` кодирует значение в строку JSON методом [Json::encode](../../../web/json/encode.md). Метод [encode](encode.md) вызывает его в формате JSON.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function encodeJson($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает значение для кодирования |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку JSON.

Метод передает в `Json::encode` флаги `0`, а не `Json::DEFAULT_OPTIONS`. Поэтому метод записывает символы Юникода, например кириллицу, кодами `\uXXXX`, а косую черту `/` — как `\/`. Символы `<`, `>`, `&`, `'` и `"` метод не заменяет кодами.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Функция `json_encode` вернула ошибку, например для строки с некорректным UTF-8. Сообщение начинается с `JSON error:` |

## Примеры

**Пример.** Код кодирует массив с кириллицей, косой чертой и тегом, затем пробует закодировать строку с некорректным UTF-8:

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

echo $field->encodeJson(['кг', 'm/s', '<b>']) . "\n";

try
{
    $field->encodeJson(["\xB1"]);
}
catch (ArgumentException $e)
{
    echo $e->getMessage();
}
```

Код выведет:

```text
["\u043a\u0433","m\/s","<b>"]
JSON error: Malformed UTF-8 characters, possibly incorrectly encoded [5]
```

## Смотрите также

- [ArrayField::decodeJson](decode-json.md)
- [ArrayField::configureSerializationJson](configure-serialization-json.md)
- [Json::encode](../../../web/json/encode.md)
