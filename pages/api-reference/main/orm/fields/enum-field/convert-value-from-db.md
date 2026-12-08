---
title: Преобразовать значение из базы данных EnumField::convertValueFromDb
description: Метод EnumField::convertValueFromDb возвращает значение колонки без изменений. При выборке ORM метод не вызывает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EnumField::convertValueFromDb` преобразует значение колонки, которое вернула база данных. У поля `EnumField` метод возвращает значение без изменений. При выборке ORM этот метод не вызывает, значение колонки приходит в том виде, в котором его вернула база данных. Метод вызывают вручную или через `SqlHelper::convertFromDb`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\EnumField`:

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

Метод возвращает переданное значение.

## Особенности

Поле хранит значение в колонке типа `varchar`, поэтому в выборке значение приходит строкой, даже если список допустимых значений задали числами. Такое значение не пройдет строгую проверку `EnumValidator` при изменении записи. Задавайте список строками — подробнее на странице [configureValues](configure-values.md).

## Примеры

**Пример.** Код создает таблицу с полем, список которого задан числами, добавляет запись и выбирает ее. Значение приходит строкой, и запись с этим значением не проходит проверку. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\EnumField;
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
            (new EnumField('LEVEL'))->configureValues([1, 2, 3]),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add(['LEVEL' => 2])->getId();
    $row = DemoUnitTable::getById($id)->fetch();
    var_dump($row['LEVEL']);

    $result = DemoUnitTable::update($id, ['LEVEL' => $row['LEVEL']]);
    echo $result->getErrors()[0]->getCode();
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
string(1) "2"
BX_INVALID_VALUE
```

## Смотрите также

- [EnumField::cast](cast.md)
- [EnumField::convertValueToDb](convert-value-to-db.md)
