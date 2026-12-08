---
title: Преобразовать значение из базы данных ArrayField::convertValueFromDb
description: Метод ArrayField::convertValueFromDb преобразует значение колонки в строку. Метод преобразует значение NULL из колонки в пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::convertValueFromDb` преобразует значение колонки, которое вернула база данных. У поля `ArrayField` метод преобразует значение в строку методом `SqlHelper::convertFromDbString`. ORM не вызывает этот метод при выборке — значение колонки сразу получает модификатор [decode](decode.md).

Метод вызывают вручную или через `SqlHelper::convertFromDb`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function convertValueFromDb($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает значение колонки из базы данных |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку. Метод преобразует значение `null` в пустую строку.

## Особенности

Метод [decode](decode.md) преобразует `NULL` и пустую строку в пустой массив. Поэтому `NULL` в колонке приходит в выборке пустым массивом, даже если поле допускает `NULL`. ORM записывает значение `null` в форматах JSON и PHP закодированной строкой, поэтому выборка возвращает `null`. Для своих функций кодирования результат зависит от функции.

## Примеры

**Пример.** Код создает таблицу с полем, которое допускает `NULL`. Первая запись получает `null` через ORM, вторая запись не получает значение поля, и в колонке остается `NULL`. Блок `finally` удаляет таблицу:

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
            (new ArrayField('OPTIONS'))->configureNullable(),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $field = DemoUnitTable::getEntity()->getField('OPTIONS');
    var_dump($field->convertValueFromDb(null));

    DemoUnitTable::add(['TAGS' => ['kg'], 'OPTIONS' => null]);
    DemoUnitTable::add(['TAGS' => ['g']]);

    $rows = DemoUnitTable::getList(['select' => ['OPTIONS'], 'order' => ['ID' => 'ASC']]);
    while ($row = $rows->fetch())
    {
        var_dump($row['OPTIONS']);
    }
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
string(0) ""
NULL
array(0) {
}
```

## Смотрите также

- [ArrayField::decode](decode.md)
- [ArrayField::convertValueToDb](convert-value-to-db.md)
