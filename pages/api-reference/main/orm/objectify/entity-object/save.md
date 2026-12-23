---
title: Сохранить объект EntityObject::save
description: Метод EntityObject::save добавляет запись для нового объекта ORM или изменяет запись для измененного, сохраняет связанные объекты и возвращает результат операции.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::save` записывает объект в базу данных. Для нового объекта метод вызывает [DataManager::add](../../data/data-manager/add.md), для измененного — [DataManager::update](../../data/data-manager/update.md) с несохраненными значениями. Затем метод сохраняет связанные объекты.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function save()
```

## Возвращаемое значение

Тип результата зависит от состояния объекта до вызова:

- `State::RAW` — результат [AddResult](../../data/add-result/index.md) метода `DataManager::add`,
- `State::CHANGED` — результат [UpdateResult](../../data/update-result/index.md) метода `DataManager::update`. Если изменились только связи `OneToMany` или [`ManyToMany`](../../fields/relations/many-to-many/index.md), метод не вызывает `update` и возвращает пустой успешный `UpdateResult`,
- `State::ACTUAL` — пустой успешный `UpdateResult`, запись не меняется,
- `State::DELETED` — пустой успешный [Result](../../data/result/index.md).

Метод добавляет в тот же результат ошибки сохранения объектов из коллекций связей `OneToMany` и `ManyToMany`. Ошибки объектов в ссылках `Reference` и записей промежуточной таблицы в результат не попадают. Проверяйте результат методом `isSuccess`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос, например нарушен уникальный индекс |

## Особенности

- После успешного сохранения новый объект получает первичный ключ. Несохраненные значения становятся прочитанными, объект переходит в состояние `State::ACTUAL`.
- Если проверка полей в `DataManager::add` или `update` нашла ошибки, объект остается в прежнем состоянии с несохраненными значениями. Исправьте значения и вызовите `save` еще раз.
- Метод сохраняет связанные объекты, которые есть в объекте. У объектов ссылок `Reference` и объектов коллекций `OneToMany` метод вызывает их `save`. Для связей `ManyToMany` метод добавляет и удаляет записи промежуточной таблицы по изменениям коллекции, а затем сохраняет объекты коллекции.
- Повторный вызов `save` того же объекта во время его сохранения, например из связанного объекта, возвращает пустой результат без записи.
- Если ошибку вернул объект из коллекции связи `OneToMany` или `ManyToMany`, запись основного объекта уже добавлена или изменена, но объект не переходит в `State::ACTUAL`. Флаг сохранения метод в этом случае не сбрасывает. Следующие вызовы `save` этого объекта ничего не пишут и возвращают пустой успешный результат.
- Значение, заданное объектом `Bitrix\Main\DB\SqlExpression`, после сохранения остается в объекте выражением. Метод [isChanged](is-changed.md) для такого поля возвращает `true`. Подробнее — в описании [sysPostSave](sys-post-save.md).
- Для объекта в состоянии `State::DELETED` метод не пишет саму запись, но сохраняет загруженные в объект связанные объекты и переводит объект в `State::ACTUAL`.

## Примеры

**Пример.** Код добавляет запись через объект, меняет ее и сохраняет еще раз. Блок `finally` удаляет временную таблицу:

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
        return 'demo_api_measure_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            (new StringField('NAME'))->configureNullable(),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $unit = DemoUnitTable::createObject();
    $unit->setCode('kg');
    $result = $unit->save();
    echo get_class($result) . ' ' . $unit->getId() . ' ' . $unit->state . "\n";

    $unit->setName('Kilogram');
    echo $unit->state . "\n";
    $result = $unit->save();
    echo get_class($result) . ' ' . $result->getAffectedRowsCount() . ' ' . $unit->state . "\n";

    echo DemoUnitTable::getByPrimary($unit->getId())->fetch()['NAME'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
Bitrix\Main\ORM\Data\AddResult 1 1
2
Bitrix\Main\ORM\Data\UpdateResult 1 1
Kilogram
```

**Пример.** Код сохраняет объект без обязательного поля, получает ошибку, заполняет поле и сохраняет снова. Блок `finally` удаляет временную таблицу:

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
        return 'demo_api_measure_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            (new StringField('NAME'))->configureNullable(),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $unit = DemoUnitTable::createObject();
    $unit->setName('Kilogram');

    $result = $unit->save();
    if (!$result->isSuccess())
    {
        echo $result->getErrors()[0]->getCode() . ' ' . $unit->state . "\n";
    }

    $unit->setCode('kg');
    $result = $unit->save();
    echo var_export($result->isSuccess(), true) . ' ' . $unit->getId();
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
BX_EMPTY_REQUIRED 0
true 1
```

## Смотрите также

- [EntityObject::delete](delete.md)
- [DataManager::createObject](../../data/data-manager/create-object.md)
- [Объекты](../../../../../orm/objects.md#save)
