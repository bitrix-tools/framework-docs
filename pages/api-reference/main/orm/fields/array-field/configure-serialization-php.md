---
title: Задать хранение в формате PHP ArrayField::configureSerializationPhp
description: Метод ArrayField::configureSerializationPhp задает хранение массива строкой функции PHP serialize.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::configureSerializationPhp` задает хранение массива строкой функции PHP `serialize`. Перед записью поле кодирует массив методом [encodePhp](encode-php.md), после выборки декодирует строку методом [decodePhp](decode-php.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function configureSerializationPhp()
```

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Метод заменяет обе функции — кодирования и декодирования. Функции из [configureSerializeCallback](configure-serialize-callback.md) и [configureUnserializeCallback](configure-unserialize-callback.md) после вызова не действуют.
- При декодировании поле не создает объекты классов. Вместо объекта из сохраненной строки поле возвращает объект `__PHP_Incomplete_Class`.
- Поле с [configureNullable](../scalar-field/configure-nullable.md) записывает значение `null` строкой `N;`. Условие `where('OPTIONS', null)` для такого поля сравнивает колонку со строкой `'N;'` и находит такую запись. Это условие не находит записи с `NULL` в колонке, например если поле не передали в `add`.

## Примеры

**Пример.** Код описывает поле в формате PHP и кодирует массив:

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

echo $field->getSerializationType() . "\n";
echo $field->encode(['unit' => 'kg', 'precision' => 2]);
```

Код выведет:

```text
php
a:2:{s:4:"unit";s:2:"kg";s:9:"precision";i:2;}
```

## Смотрите также

- [ArrayField::configureSerializationJson](configure-serialization-json.md)
- [ArrayField::decodePhp](decode-php.md)
