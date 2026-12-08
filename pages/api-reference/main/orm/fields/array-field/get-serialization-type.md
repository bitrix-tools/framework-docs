---
title: Получить тип формата хранения ArrayField::getSerializationType
description: Метод ArrayField::getSerializationType возвращает тип формата, в котором поле хранит массив, — json, php или custom.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::getSerializationType` возвращает тип формата, в котором поле хранит массив.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function getSerializationType(): string
```

## Возвращаемое значение

Метод возвращает строку:

- `json` — константа `ArrayField::SERIALIZATION_TYPE_JSON`, формат по умолчанию и после [configureSerializationJson](configure-serialization-json.md),
- `php` — константа `ArrayField::SERIALIZATION_TYPE_PHP`, после [configureSerializationPhp](configure-serialization-php.md),
- `custom` — после [configureSerializeCallback](configure-serialize-callback.md) или [configureUnserializeCallback](configure-unserialize-callback.md).

## Особенности

Тип формата влияет на условие `null` в фильтре. Для поля в формате `php` условие `where('OPTIONS', null)` сравнивает колонку со строкой `'N;'` — так метод [encodePhp](encode-php.md) кодирует `null`. Для полей других форматов условие строит SQL `IS NULL` и не находит `null`, который ORM записала строкой `null`.

## Примеры

**Пример.** Код выводит тип формата трех полей:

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

foreach (['TAGS', 'OPTIONS', 'CODES'] as $name)
{
    echo $name . ' ' . $entity->getField($name)->getSerializationType() . "\n";
}
```

Код выведет:

```text
TAGS json
OPTIONS php
CODES custom
```

## Смотрите также

- [ArrayField::configureSerializationJson](configure-serialization-json.md)
- [ArrayField::configureSerializationPhp](configure-serialization-php.md)
- [ConditionTree::where](../../query/filter/condition-tree/where.md)
