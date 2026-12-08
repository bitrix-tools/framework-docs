---
title: Переписать элемент под первичным ключом Collection::sysOnObjectPrimarySet
description: Служебный метод Collection::sysOnObjectPrimarySet переписывает новый объект коллекции под первичным ключом, когда объект получил ключ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::sysOnObjectPrimarySet` переписывает элемент коллекции под первичным ключом, когда новый объект получил ключ. До этого коллекция хранит новый объект под хешем объекта.

Метод — обработчик события объекта. Метод [add](add.md) подписывает его на новый объект без ключа методом `EntityObject::sysAddOnPrimarySetListener`. Объект вызывает обработчик, когда получает ключ, — после [save](../entity-object/save.md) объекта или когда сеттер задает поле первичного ключа. Метод [save](save.md) коллекции не вызывает обработчик. Вызывать метод в коде приложения не нужно.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function sysOnObjectPrimarySet($object)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| object\* | [EntityObject](../entity-object/index.md) | Задает объект, который получил первичный ключ |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод переносит под новый ключ и отметки [add](add.md) и [remove](remove.md). Если объекта под хешем в коллекции нет, метод ничего не делает.

## Примеры

**Пример.** Код добавляет новый объект в коллекцию и сохраняет объект. Ключ элемента меняется с хеша на `ID` записи. Блок `finally` удаляет временную таблицу:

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
        return 'demo_api_col_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            new StringField('NAME'),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $units = DemoUnitTable::createCollection();
    $unit = DemoUnitTable::createObject();
    $unit->setCode('kg');
    $units->add($unit);

    var_dump($units->hasByPrimary(1));
    $unit->save();
    var_dump($units->hasByPrimary(1));
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `bool(false)` и `bool(true)`.

## Смотрите также

- [Collection::add](add.md)
- [EntityObject::save](../entity-object/save.md)
