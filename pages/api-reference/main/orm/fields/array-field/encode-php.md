---
title: Закодировать значение функцией serialize ArrayField::encodePhp
description: Метод ArrayField::encodePhp кодирует значение в строку функцией PHP serialize.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::encodePhp` кодирует значение в строку функцией PHP `serialize`. Метод [encode](encode.md) вызывает его после [configureSerializationPhp](configure-serialization-php.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function encodePhp($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает значение для кодирования |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку `serialize`. Метод кодирует значение `null` строкой `N;`.

## Примеры

**Пример.** Код кодирует массив и `null`:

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
            (new ArrayField('OPTIONS'))->configureSerializationPhp(),
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('OPTIONS');

echo $field->encodePhp(['precision' => 2]) . "\n";
echo $field->encodePhp(null);
```

Код выведет:

```text
a:1:{s:9:"precision";i:2;}
N;
```

## Смотрите также

- [ArrayField::decodePhp](decode-php.md)
- [ArrayField::configureSerializationPhp](configure-serialization-php.md)
