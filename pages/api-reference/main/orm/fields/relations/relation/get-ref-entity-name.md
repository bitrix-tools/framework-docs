---
title: Получить имя связанной сущности Relation::getRefEntityName
description: Метод Relation::getRefEntityName возвращает имя связанной сущности в том виде, в каком его сохранил конструктор наследника поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Relation::getRefEntityName` возвращает имя связанной сущности, которое сохранил конструктор наследника поля. Метод не загружает сущность и не обращается к базе данных.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\Relation`:

```php
public function getRefEntityName()
```

## Возвращаемое значение

Метод возвращает строку с именем класса сущности. Имя начинается с обратной косой черты, окончания `Table` в нем нет. Конструктор наследника получает такое имя методом `Entity::normalizeName`, например для класса `DemoUnitGroupTable` возвращается `\DemoUnitGroup`.

Если в конструктор поля передали объект `Entity`, имя берется из метода `getFullName` этой сущности.

## Особенности

Если поле создали с классом объекта сущности, первый вызов [getRefEntity](get-ref-entity.md) заменяет имя на класс сущности. До вызова метод возвращает класс объекта, например `\EO_DemoUnitGroup`, после вызова — класс сущности `\DemoUnitGroupTable`.

## Примеры

**Пример.** Код выводит имя связанной сущности для поля `GROUP` сущности `DemoUnitTable`:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Query\Join;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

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
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('GROUP');

echo $field->getRefEntityName();
```

Код выведет `\DemoUnitGroup`.

## Смотрите также

- [Relation::getRefEntity](get-ref-entity.md)
- [Reference](../reference/index.md)
