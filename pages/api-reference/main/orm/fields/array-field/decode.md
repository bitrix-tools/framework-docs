---
title: Декодировать значение ArrayField::decode
description: Метод ArrayField::decode декодирует строку из базы данных функцией текущего формата. Для пустой строки метод возвращает пустой массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::decode` декодирует строку из базы данных функцией текущего формата. Конструктор поля добавляет метод модификатором выборки, поэтому ORM вызывает его для каждой выбранной записи.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function decode($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку из колонки |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Для пустой строки и `null` метод возвращает пустой массив и функцию декодирования не вызывает.

Для другой строки метод возвращает результат функции декодирования:

- [decodeJson](decode-json.md) — для формата по умолчанию и после [configureSerializationJson](configure-serialization-json.md),
- [decodePhp](decode-php.md) — после [configureSerializationPhp](configure-serialization-php.md),
- функции из [configureUnserializeCallback](configure-unserialize-callback.md).

Результат может быть не массивом. Строка `null` в формате JSON дает `null`, строка `0` — число `0`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поле в формате JSON получило некорректную строку JSON |

## Особенности

Запись с `NULL` в колонке приходит в выборке пустым массивом, даже если поле допускает `NULL`.

## Примеры

**Пример.** Код декодирует строку JSON, пустую строку и строку `null`:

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
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('TAGS');

var_dump($field->decode('["kg","g"]'), $field->decode(''), $field->decode('null'));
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
NULL
```

## Смотрите также

- [ArrayField::encode](encode.md)
- [ArrayField::convertValueFromDb](convert-value-from-db.md)
- [DataManager::getList](../../data/data-manager/get-list.md)
