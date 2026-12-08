---
title: Сделать поле приватным ScalarField::configurePrivate
description: Метод ScalarField::configurePrivate запрещает поле в фильтре запроса, а в выборке — пока запрос не разрешит приватные поля. Выборка по маске * пропускает приватное поле.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configurePrivate` делает поле приватным. Так отмечают поля, которые не должны случайно попасть в выборку. Например, в [UserTable](../../../user-table/index.md) приватное поле — `PASSWORD`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configurePrivate($value = true)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `bool` | Делает поле приватным при `true` и обычным при `false`. Метод приводит значение к `bool`. По умолчанию — `true` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

Запрос `Query` обрабатывает приватное поле так:

- маска в `select`, например `*`, пропускает поле без ошибки,
- поле, указанное по имени в `select`, `order` или `group`, вызывает `Bitrix\Main\SystemException`, пока запрос не разрешит приватные поля,
- поле в `filter` вызывает `Bitrix\Main\SystemException`, даже если запрос разрешает приватные поля.

Разрешение дает [Query::enablePrivateFields](../../query/query/enable-private-fields.md) или параметр `'private_fields' => true` в `getList`.

Настройка не мешает записывать значение поля методами `add` и `update`.

## Примеры

**Пример.** Код создает временную таблицу с приватным полем `SECRET` и добавляет запись. Затем код выбирает запись тремя способами. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\SystemException;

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
            new StringField('CODE'),
            (new StringField('SECRET'))->configurePrivate(),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    DemoUnitTable::add(['CODE' => 'kg', 'SECRET' => 'token']);

    echo implode(',', array_keys(DemoUnitTable::getRow(['select' => ['*']]))) . "\n";

    try
    {
        DemoUnitTable::getRow(['select' => ['CODE', 'SECRET']]);
    }
    catch (SystemException $exception)
    {
        echo get_class($exception) . "\n";
    }

    $row = DemoUnitTable::getRow(['select' => ['CODE', 'SECRET'], 'private_fields' => true]);
    echo $row['SECRET'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
ID,CODE
Bitrix\Main\SystemException
token
```

## Смотрите также

- [ScalarField::isPrivate](is-private.md)
- [Query::enablePrivateFields](../../query/query/enable-private-fields.md)
- [Query::isFieldPrivate](../../query/query/is-field-private.md)
