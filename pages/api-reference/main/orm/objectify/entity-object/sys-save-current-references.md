---
title: Сохранить объекты из полей Reference EntityObject::sysSaveCurrentReferences
description: Метод EntityObject::sysSaveCurrentReferences сохраняет объекты, которые код записал в поля Reference и которые еще не сохранены вместе с объектом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::sysSaveCurrentReferences` сохраняет объекты, которые код записал в поля [Reference](../../fields/relations/reference/index.md) методом [set](set.md) или именованным сеттером, например `setGroup`. Сам объект метод не записывает.

Ядро вызывает метод само в конце `sysSaveRelations`. Это происходит, когда [save](save.md) успешно добавляет или изменяет запись, а также при вызове [delete](delete.md) объекта. Коду приложения вызывать метод не нужно — метод `save` сам сохраняет новые связанные объекты.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function sysSaveCurrentReferences()
```

## Возвращаемое значение

Метод ничего не возвращает. Он не проверяет результаты сохранения связанных объектов и никуда не передает ошибки проверки их полей, например пустое обязательное поле.

## Особенности

Если связанный объект новый, его ключ появится только после сохранения. Внешний ключ текущего объекта, например `GROUP_ID`, получит значение через обработчик `sysAddOnPrimarySetListener`, который добавил сеттер связи.

## Примеры

**Пример.** Код создает временные таблицы, записывает в новую единицу измерения новую группу и сохраняет только группу. Блок `finally` удаляет таблицы:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Query\Join;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMeasureGroupTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measure_groups';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('NAME'),
        ];
    }
}

class DemoMeasureTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measures';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            new IntegerField('GROUP_ID'),
            new Reference('GROUP', DemoMeasureGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID')),
        ];
    }
}

DemoMeasureGroupTable::getEntity()->createDbTable();

try
{
    $group = DemoMeasureGroupTable::createObject();
    $group->setName('Mass');

    $measure = DemoMeasureTable::createObject();
    $measure->setCode('kg');
    $measure->setGroup($group);

    $measure->sysSaveCurrentReferences();

    echo $group->getId() . ' ' . $measure->getGroupId() . ' ' . $measure->sysGetState();
}
finally
{
    Application::getConnection()->dropTable(DemoMeasureGroupTable::getTableName());
}
```

Код выведет `1 1 0`. Группа сохранена, единица измерения получила ее ключ, но сама осталась новой — состояние `State::RAW`.

## Смотрите также

- [EntityObject::save](save.md)
- [Reference](../../fields/relations/reference/index.md)
