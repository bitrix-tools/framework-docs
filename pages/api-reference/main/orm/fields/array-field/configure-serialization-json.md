---
title: Задать хранение в JSON ArrayField::configureSerializationJson
description: Метод ArrayField::configureSerializationJson задает хранение массива строкой JSON. Поле получает этот формат по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::configureSerializationJson` задает хранение массива строкой JSON. Перед записью поле кодирует массив методом [encodeJson](encode-json.md), после выборки декодирует строку методом [decodeJson](decode-json.md).

Конструктор поля вызывает метод сам, поэтому JSON — формат по умолчанию. Вызов нужен, чтобы вернуть JSON после другого формата.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function configureSerializationJson()
```

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Метод заменяет обе функции — кодирования и декодирования. Функции из [configureSerializeCallback](configure-serialize-callback.md) и [configureUnserializeCallback](configure-unserialize-callback.md) после вызова не действуют.
- Поле кодирует JSON без флагов `Json::DEFAULT_OPTIONS`. Поле записывает кириллицу кодами `\uXXXX`, а косую черту `/` — как `\/`.
- Поле с [configureNullable](../scalar-field/configure-nullable.md) записывает значение `null` строкой `null`. Условие `where('TAGS', null)` строит SQL `IS NULL` и такую запись не находит.

## Примеры

**Пример.** Код задает полю формат PHP, затем возвращает JSON и кодирует массив:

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
            (new ArrayField('TAGS'))
                ->configureSerializationPhp()
                ->configureSerializationJson(),
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('TAGS');

echo $field->getSerializationType() . "\n";
echo $field->encode(['unit' => 'кг', 'path' => 'a/b']);
```

Код выведет:

```text
json
{"unit":"\u043a\u0433","path":"a\/b"}
```

## Смотрите также

- [ArrayField::configureSerializationPhp](configure-serialization-php.md)
- [ArrayField::encodeJson](encode-json.md)
- [Json::encode](../../../web/json/encode.md)
