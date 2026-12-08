---
title: ArrayField — поле ORM для хранения массива
description: Класс Bitrix\Main\ORM\Fields\ArrayField описывает в getMap поле, которое хранит массив в одной колонке строкой JSON, строкой PHP serialize или в своем формате.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Поле `ArrayField` описывает в методе `getMap` колонку, которая хранит массив, например список кодов или набор настроек записи. Перед записью поле кодирует массив в строку, после выборки декодирует строку обратно в массив.

Методы, которые задают формат строки:

- [configureSerializationJson](configure-serialization-json.md) — JSON, формат по умолчанию,
- [configureSerializationPhp](configure-serialization-php.md) — функция PHP `serialize`,
- [configureSerializeCallback](configure-serialize-callback.md) и [configureUnserializeCallback](configure-unserialize-callback.md) — свои функции кодирования и декодирования.

Метод [Entity::createDbTable](../../entity/create-db-table.md) создает для поля колонку `varchar(255)`. Для длинных массивов создайте колонку типа `text` сами.

Подробнее о модификаторах значений — в статье [ORM: основные операции](../../../../../orm/entity-operations.md), раздел «Форматирование значений».

**Пример.** Метод `getMap` описывает поле `TAGS` в формате JSON и поле `OPTIONS` в формате PHP. Код создает таблицу, добавляет запись с массивами и выбирает ее. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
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
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add([
        'TAGS' => ['kg', 'g'],
        'OPTIONS' => ['precision' => 2],
    ])->getId();

    $row = DemoUnitTable::getById($id)->fetch();

    var_export($row['TAGS']);
    echo "\n";
    var_export($row['OPTIONS']);
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
array (
  0 => 'kg',
  1 => 'g',
)
array (
  'precision' => 2,
)
```

## Методы класса

### Формат хранения

| Метод | Описание | С версии |
| --- | --- | --- |
| [configureSerializationJson](configure-serialization-json.md) | Задает хранение массива строкой JSON | |
| [configureSerializationPhp](configure-serialization-php.md) | Задает хранение массива строкой PHP `serialize` | |
| [configureSerializeCallback](configure-serialize-callback.md) | Задает свою функцию кодирования массива в строку | |
| [configureUnserializeCallback](configure-unserialize-callback.md) | Задает свою функцию декодирования строки в массив | |
| [getSerializationType](get-serialization-type.md) | Возвращает тип формата хранения | |

### Кодирование и декодирование

| Метод | Описание | С версии |
| --- | --- | --- |
| [encode](encode.md) | Кодирует значение функцией текущего формата | |
| [decode](decode.md) | Декодирует строку функцией текущего формата | |
| [encodeJson](encode-json.md) | Кодирует значение в JSON | |
| [decodeJson](decode-json.md) | Декодирует строку JSON | |
| [encodePhp](encode-php.md) | Кодирует значение функцией `serialize` | |
| [decodePhp](decode-php.md) | Декодирует строку функцией `unserialize` | |

### Преобразование значений

| Метод | Описание | С версии |
| --- | --- | --- |
| [cast](cast.md) | Приводит значение для объекта ORM к массиву | |
| [convertValueFromDb](convert-value-from-db.md) | Преобразует значение колонки в строку | |
| [convertValueToDb](convert-value-to-db.md) | Преобразует значение в строку для SQL-запроса | |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `SERIALIZATION_TYPE_JSON` | `'json'` | Обозначает формат JSON |
| `SERIALIZATION_TYPE_PHP` | `'php'` | Обозначает формат PHP `serialize` |

Для своих функций кодирования метод [getSerializationType](get-serialization-type.md) возвращает строку `custom`. Константы для нее нет.

## Наследование

Класс наследует [Bitrix\Main\ORM\Fields\ScalarField](../scalar-field/index.md).

### Реализация методов базового класса

#|
|| Метод | Особенность реализации ||
|| `__construct($name, $parameters = [])` | Включает формат JSON и добавляет модификатор сохранения [encode](encode.md) и модификатор выборки [decode](decode.md). Массив `parameters` — старый формат настроек, для нового кода используйте методы `configure*` ||
|| [isValueEmpty](../scalar-field/is-value-empty.md) | Считает пустым пустой массив. Значения других типов проверяет как `ScalarField` ||
|| [getGetterTypeHint](../scalar-field/get-getter-type-hint.md), [getSetterTypeHint](../scalar-field/get-setter-type-hint.md) | Возвращают тип `array`, для поля с `NULL` — `null|array` ||
|#

### Унаследованные методы

Методы [configureRequired](../scalar-field/configure-required.md), [configureNullable](../scalar-field/configure-nullable.md), [configureDefaultValue](../scalar-field/configure-default-value.md) и другие работают как в классе `ScalarField`.

## Смотрите также

- [ScalarField](../scalar-field/index.md)
- [Json](../../../web/json/index.md)
- [DataManager::add](../../data/data-manager/add.md)
- [ORM: основные операции](../../../../../orm/entity-operations.md)
