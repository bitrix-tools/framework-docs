---
title: Отметить поле автоинкрементом ScalarField::configureAutocomplete
description: Метод ScalarField::configureAutocomplete отмечает поле, значение которого создает база данных при добавлении записи. Обычно его вызывают у первичного ключа ID.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configureAutocomplete` отмечает поле, значение которого создает база данных при добавлении записи. Обычно его вызывают вместе с [configurePrimary](configure-primary.md) у поля `ID`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configureAutocomplete($value = true)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `bool` | Включает автоинкремент при `true` и отключает при `false`. Метод приводит значение к `bool`. По умолчанию — `true` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Если поле одновременно первичный ключ, объект `Entity` запоминает его как поле автоинкремента. Метод [Entity::getAutoIncrement](../../entity/get-auto-increment.md) возвращает имя поля, а метод `add` берет из него идентификатор новой записи для `AddResult::getId`.
- Метод [Entity::createDbTable](../../entity/create-db-table.md) добавляет к колонке `AUTO_INCREMENT` в MySQL. Отметка действует для любого поля с `configureAutocomplete`, даже если оно не входит в первичный ключ.
- Метод `add` не передает в запрос значение `null` первичного ключа с автоинкрементом.

## Примеры

**Пример.** Код создает временную таблицу, добавляет две записи и выводит идентификаторы, которые создала база данных. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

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
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $first = DemoUnitTable::add(['CODE' => 'kg']);
    $second = DemoUnitTable::add(['CODE' => 'm']);

    echo $first->getId() . ' ' . $second->getId();
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `1 2`.

## Смотрите также

- [ScalarField::isAutocomplete](is-autocomplete.md)
- [ScalarField::configurePrimary](configure-primary.md)
- [DataManager::add](../../data/data-manager/add.md)
