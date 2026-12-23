---
title: Получить правило каскадного удаления Relation::getCascadeDeletePolicy
description: Метод Relation::getCascadeDeletePolicy возвращает правило каскадного удаления, записанное в поле связи. Правило читает метод delete объекта ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Relation::getCascadeDeletePolicy` возвращает правило каскадного удаления, записанное в поле связи. Значение задает метод [configureCascadeDeletePolicy](configure-cascade-delete-policy.md) или наследник поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\Relation`:

```php
public function getCascadeDeletePolicy()
```

## Возвращаемое значение

Метод возвращает константу класса `Bitrix\Main\ORM\Fields\Relations\CascadePolicy` или `null`, если значение не задано. В самом классе `Relation` свойство не заполнено, значение по умолчанию задает наследник поля.

| Поле | Значение по умолчанию |
| --- | --- |
| `Reference` | `CascadePolicy::NO_ACTION` |
| `OneToMany` | `CascadePolicy::SET_NULL` |
| [`ManyToMany`](../many-to-many/index.md) | `CascadePolicy::NO_ACTION` |

## Особенности

Правило читает метод `delete` объекта ORM. Действие зависит от наследника поля. У поля `ManyToMany` ветки `FOLLOW_ORPHANS` и `SET_NULL` пустые, записи таблицы-связки удаляются при любом правиле.

Как правила действуют при сохранении и удалении объектов, разбирает раздел [Сохранение и удаление связанных объектов](../../../../../../orm/entity-relations.md#cascade).

## Примеры

**Пример.** Код выводит правило удаления для полей `Reference`, `OneToMany` и `ManyToMany` демо-сущностей:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\ManyToMany;
use Bitrix\Main\ORM\Fields\Relations\OneToMany;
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
            new OneToMany('UNITS', DemoUnitTable::class, 'GROUP'),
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

$unitEntity = DemoUnitTable::getEntity();
$groupEntity = DemoUnitGroupTable::getEntity();

echo 'GROUP ' . var_export($unitEntity->getField('GROUP')->getCascadeDeletePolicy(), true) . "\n";
echo 'UNITS ' . var_export($groupEntity->getField('UNITS')->getCascadeDeletePolicy(), true) . "\n";
echo 'TAGS ' . var_export($unitEntity->getField('TAGS')->getCascadeDeletePolicy(), true) . "\n";
```

Код выведет:

```text
GROUP 1
UNITS 2
TAGS 1
```

## Смотрите также

- [Relation::configureCascadeDeletePolicy](configure-cascade-delete-policy.md)
- [Сохранение и удаление связанных объектов](../../../../../../orm/entity-relations.md#cascade)
