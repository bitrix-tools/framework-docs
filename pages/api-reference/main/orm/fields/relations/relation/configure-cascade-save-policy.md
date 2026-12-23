---
title: Задать правило каскадного сохранения Relation::configureCascadeSavePolicy
description: Метод Relation::configureCascadeSavePolicy записывает в поле связи константу CascadePolicy и возвращает поле для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Relation::configureCascadeSavePolicy` записывает в поле связи правило каскадного сохранения и возвращает это же поле для цепочки вызовов. Метод `save` объекта ORM записанное значение не читает, поэтому отключить сохранение связанных объектов этим методом нельзя.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\Relation`:

```php
public function configureCascadeSavePolicy($cascadeSavePolicy)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cascadeSavePolicy\* | `int` | Задает правило каскадного сохранения, константа класса `Bitrix\Main\ORM\Fields\Relations\CascadePolicy`. Метод не сверяет значение с константами и записывает любое переданное число |

Сигнатура PHP не объявляет тип `cascadeSavePolicy`.

## Возвращаемое значение

Метод возвращает поле связи, у которого вызван, — объект `Relation`. Поэтому вызов ставят в цепочку за конструктором поля.

## Особенности

Значение по умолчанию задает наследник поля, а не класс `Relation`: `Reference` и [`ManyToMany`](../many-to-many/index.md) используют `CascadePolicy::NO_ACTION`, `OneToMany` — `CascadePolicy::FOLLOW`.

Метод `save` объекта ORM сохраняет связанные объекты при любом значении правила. В методе `EntityObject::sysSaveRelations` переменная `$saveCascade` равна `true`, а правило сохранения там не читается.

Метод `getCascadeSavePolicy` нигде не вызывается в модулях ядра. Записанное значение читает только собственный код.

## Примеры

**Пример.** Код описывает две сущности, задает полю `GROUP` правило `CascadePolicy::FOLLOW` и выводит записанное значение:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\CascadePolicy;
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
            (new Reference('GROUP', DemoUnitGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID')))
                ->configureCascadeSavePolicy(CascadePolicy::FOLLOW),
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('GROUP');

echo $field->getCascadeSavePolicy();
```

Код выведет `3`.

## Смотрите также

- [Relation::getCascadeSavePolicy](get-cascade-save-policy.md)
- [Сохранение и удаление связанных объектов](../../../../../../orm/entity-relations.md#cascade)
