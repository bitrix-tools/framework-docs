---
title: Задать правило каскадного удаления Relation::configureCascadeDeletePolicy
description: Метод Relation::configureCascadeDeletePolicy записывает в поле связи константу CascadePolicy и возвращает поле для цепочки вызовов. Правило читает метод delete объекта ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Relation::configureCascadeDeletePolicy` записывает в поле связи правило каскадного удаления и возвращает это же поле для цепочки вызовов. Правило читает метод `delete` объекта ORM.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\Relation`:

```php
public function configureCascadeDeletePolicy($cascadeDeletePolicy)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cascadeDeletePolicy\* | `int` | Задает правило каскадного удаления, константа класса `Bitrix\Main\ORM\Fields\Relations\CascadePolicy`: `NO_ACTION` — `1`, `SET_NULL` — `2`, `FOLLOW` — `3`, `FOLLOW_ORPHANS` — `4`. Метод не сверяет значение с константами и записывает любое переданное число |

Сигнатура PHP не объявляет тип `cascadeDeletePolicy`.

## Возвращаемое значение

Метод возвращает поле связи, у которого вызван, — объект `Relation`. Поэтому вызов ставят в цепочку за конструктором поля.

## Особенности

Метод `delete` объекта ORM читает правило поля и обрабатывает связанные записи. Действие зависит от наследника поля.

| Поле | Правило по умолчанию | Что делает `delete` |
| --- | --- | --- |
| `Reference` | `CascadePolicy::NO_ACTION` | С правилом `FOLLOW` вызывает `delete` у связанного объекта. С остальными правилами не меняет связанный объект |
| `OneToMany` | `CascadePolicy::SET_NULL` | С правилом `FOLLOW` загружает коллекцию и удаляет каждый объект. С правилом `SET_NULL` отвязывает объекты от удаляемой записи. С правилом `NO_ACTION` не меняет связанные объекты |
| [`ManyToMany`](../many-to-many/index.md) | `CascadePolicy::NO_ACTION` | Удаляет записи таблицы-связки при любом правиле. Связанные объекты остаются в базе данных |

У поля `ManyToMany` ветки `FOLLOW_ORPHANS` и `SET_NULL` в методе `delete` пустые. Записи таблицы-связки удаляются при любой политике.

Как правила действуют при сохранении и удалении объектов, разбирает раздел [Сохранение и удаление связанных объектов](../../../../../../orm/entity-relations.md#cascade).

## Примеры

**Пример.** Код описывает две сущности, задает полю `UNITS` правило `CascadePolicy::FOLLOW` и выводит записанное значение:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\CascadePolicy;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Fields\Relations\OneToMany;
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
        ];
    }
}

$field = DemoUnitGroupTable::getEntity()->getField('UNITS');

$field->configureCascadeDeletePolicy(CascadePolicy::FOLLOW);

echo $field->getCascadeDeletePolicy();
```

Код выведет `3`.

## Смотрите также

- [Relation::getCascadeDeletePolicy](get-cascade-delete-policy.md)
- [Сохранение и удаление связанных объектов](../../../../../../orm/entity-relations.md#cascade)
