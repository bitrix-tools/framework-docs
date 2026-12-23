---
title: Убрать объект из коллекции Collection::remove
description: Метод Collection::remove убирает объект из коллекции и отмечает его как удаленный. Метод не удаляет запись в базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::remove` убирает объект из коллекции. Запись в базе данных остается, потому что метод [save](save.md) коллекции не обрабатывает удаленные объекты. Исключение — коллекция в поле `OneToMany` с правилом `CascadePolicy::FOLLOW`. Для нее `save` владельца удаляет такую запись. Чтобы удалить запись, вызовите [delete](../entity-object/delete.md) объекта или [DataManager::delete](../../data/data-manager/delete.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function remove(EntityObject $object)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| object\* | [EntityObject](../entity-object/index.md) | Задает объект таблицы коллекции |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Объект принадлежит другой таблице |

## Особенности

- Метод ищет объект по первичному ключу, поэтому можно передать другой объект с тем же ключом.
- Метод пропускает объект с удаленной записью и оставляет его в коллекции.
- Объект получает отметку «удален». Метод [save](../entity-object/save.md) объекта-владельца читает отметку, когда коллекция — значение его поля-связи `OneToMany` или [`ManyToMany`](../../fields/relations/many-to-many/index.md). Результат `save` владельца зависит от связи. Для `ManyToMany` метод удаляет связь с объектом. Для `OneToMany` с правилом `CascadePolicy::FOLLOW` удаляет запись. Для `OneToMany` с правилом по умолчанию `SET_NULL` связь остается — чтобы обнулить ее, вызовите метод владельца `removeFrom<Поле>()`. Подробнее — в статье [Связи сущностей](../../../../../orm/entity-relations.md).
- Если у объекта есть отметка «добавлен» от метода [add](add.md), метод убирает его без отметки «удален». Отметку «добавлен» снимает только `save` объекта-владельца, [save](save.md) коллекции ее не снимает.
- Метод передает работу методу [sysRemove](sys-remove.md).

## Примеры

**Пример.** Код убирает объект из коллекции и сохраняет коллекцию. Запись остается в таблице. Блок `finally` удаляет временную таблицу:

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
    DemoUnitTable::add(['CODE' => 'kg']);
    DemoUnitTable::add(['CODE' => 'g']);

    $units =
        DemoUnitTable::query()
            ->setSelect(['ID', 'CODE'])
            ->fetchCollection()
    ;

    $units->remove($units->getByPrimary(1));
    $units->save();

    echo count($units) . ' ' . DemoUnitTable::getCount();
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `1 2`.

## Смотрите также

- [Collection::removeByPrimary](remove-by-primary.md)
- [Collection::add](add.md)
