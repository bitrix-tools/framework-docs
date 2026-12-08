---
title: Декодировать строку функцией unserialize ArrayField::decodePhp
description: Метод ArrayField::decodePhp декодирует строку функцией PHP unserialize и не создает объекты классов из строки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::decodePhp` декодирует строку функцией PHP `unserialize` с параметром `allowed_classes` со значением `false`. Метод [decode](decode.md) вызывает его после [configureSerializationPhp](configure-serialization-php.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function decodePhp($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку `serialize` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает декодированное значение. Для строки, которую `unserialize` не может разобрать, метод возвращает `false`.

Метод не создает объекты классов. Вместо объекта из строки метод возвращает объект `__PHP_Incomplete_Class`.

## Примеры

**Пример.** Код декодирует массив, объект `stdClass` и некорректную строку:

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

var_export($field->decodePhp('a:1:{s:9:"precision";i:2;}'));
echo "\n" . get_class($field->decodePhp('O:8:"stdClass":0:{}')) . "\n";
var_dump($field->decodePhp('broken'));
```

Код выведет:

```text
array (
  'precision' => 2,
)
__PHP_Incomplete_Class
bool(false)
```

## Смотрите также

- [ArrayField::encodePhp](encode-php.md)
- [ArrayField::decode](decode.md)
