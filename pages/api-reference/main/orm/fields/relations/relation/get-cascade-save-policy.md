---
title: Получить правило каскадного сохранения Relation::getCascadeSavePolicy
description: Метод Relation::getCascadeSavePolicy возвращает правило каскадного сохранения, записанное в поле связи. Метод save объекта ORM это значение не читает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Relation::getCascadeSavePolicy` возвращает правило каскадного сохранения, записанное в поле связи. Значение задает метод [configureCascadeSavePolicy](configure-cascade-save-policy.md) или наследник поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\Relation`:

```php
public function getCascadeSavePolicy()
```

## Возвращаемое значение

Метод возвращает константу класса `Bitrix\Main\ORM\Fields\Relations\CascadePolicy` или `null`, если значение не задано. В самом классе `Relation` свойство не заполнено, значение по умолчанию задает наследник поля.

| Поле | Значение по умолчанию |
| --- | --- |
| `Reference` | `CascadePolicy::NO_ACTION` |
| `OneToMany` | `CascadePolicy::FOLLOW` |
| [`ManyToMany`](../many-to-many/index.md) | `CascadePolicy::NO_ACTION` |

## Особенности

Метод `save` объекта ORM значение не читает. В методе `EntityObject::sysSaveRelations` переменная `$saveCascade` равна `true`, поэтому связанные объекты сохраняются при любом правиле.

В модулях ядра метод нигде не вызывается. Записанное правило читает только собственный код.

## Примеры

**Пример.** Код выводит правило сохранения для полей `Reference`, `OneToMany` и `ManyToMany` демо-сущностей:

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

echo 'GROUP ' . var_export($unitEntity->getField('GROUP')->getCascadeSavePolicy(), true) . "\n";
echo 'UNITS ' . var_export($groupEntity->getField('UNITS')->getCascadeSavePolicy(), true) . "\n";
echo 'TAGS ' . var_export($unitEntity->getField('TAGS')->getCascadeSavePolicy(), true) . "\n";
```

Код выведет:

```text
GROUP 1
UNITS 3
TAGS 1
```

## Смотрите также

- [Relation::configureCascadeSavePolicy](configure-cascade-save-policy.md)
- [Сохранение и удаление связанных объектов](../../../../../../orm/entity-relations.md#cascade)
