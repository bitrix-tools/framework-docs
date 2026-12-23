---
title: Получить тип значения геттера Relation::getGetterTypeHint
description: Метод Relation::getGetterTypeHint возвращает имя класса объекта связанной сущности для аннотации геттера. У полей OneToMany и ManyToMany геттер возвращает коллекцию, а метод все равно возвращает класс объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Relation::getGetterTypeHint` возвращает имя класса объекта связанной сущности. Генератор аннотаций подставляет эту строку в аннотацию `@method` геттера поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\Relation`:

```php
public function getGetterTypeHint()
```

## Возвращаемое значение

Метод возвращает строку с именем класса объекта связанной сущности. Метод получает сущность методом [getRefEntity](get-ref-entity.md) и возвращает результат ее метода `getObjectClass`, например `\EO_DemoUnitGroup`.

## Особенности

У полей `OneToMany` и [`ManyToMany`](../many-to-many/index.md) геттер возвращает коллекцию, но метод все равно возвращает класс объекта. Класс коллекции генератор аннотаций берет у связанной сущности отдельно.

Метод загружает связанную сущность, поэтому первый вызов получает ее по имени. Докблок метода объявляет исключения `\Bitrix\Main\ArgumentException` и `\Bitrix\Main\SystemException`.

## Примеры

**Пример.** Код выводит тип геттера для поля `Reference` и поля `ManyToMany` демо-сущностей:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\ManyToMany;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Query\Join;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoTagTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_tag';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary(),
        ];
    }
}

class DemoUnitGroupTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_unit_group';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary(),
        ];
    }
}

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_unit';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary(),
            new IntegerField('GROUP_ID'),
            new Reference('GROUP', DemoUnitGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID')),
            new ManyToMany('TAGS', DemoTagTable::class),
        ];
    }
}

$entity = DemoUnitTable::getEntity();

foreach (['GROUP', 'TAGS'] as $name)
{
    echo $name . ' ' . $entity->getField($name)->getGetterTypeHint() . "\n";
}
```

Код выведет:

```text
GROUP \EO_DemoUnitGroup
TAGS \EO_DemoTag
```

## Смотрите также

- [ITypeHintable::getGetterTypeHint](../../i-type-hintable/get-getter-type-hint.md)
- [Relation::getSetterTypeHint](get-setter-type-hint.md)
