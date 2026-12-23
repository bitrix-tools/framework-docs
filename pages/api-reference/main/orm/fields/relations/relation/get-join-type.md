---
title: Получить тип соединения таблиц Relation::getJoinType
description: Метод Relation::getJoinType возвращает тип соединения таблиц, записанный в поле связи. Значение по умолчанию задает наследник поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Relation::getJoinType` возвращает тип соединения таблиц, записанный в поле связи. Тип задает метод [configureJoinType](configure-join-type.md) или наследник поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\Relation`:

```php
public function getJoinType()
```

## Возвращаемое значение

Метод возвращает строку с типом соединения или `null`, если тип не задан. Значение по умолчанию задает наследник поля.

| Поле | Значение по умолчанию |
| --- | --- |
| `Reference` | `LEFT` |
| `OneToMany` | `null`, тип не задан |
| [`ManyToMany`](../many-to-many/index.md) | `LEFT` |

У поля `OneToMany` своей колонки в таблице нет, поэтому запрос берет тип соединения поля `Reference` связанной сущности. Условие записано выражением `getJoinType() ?: $ref_field->getJoinType()`, а поле `Reference` по умолчанию использует `LEFT`.

## Примеры

**Пример.** Код выводит тип соединения для поля `Reference` и поля `OneToMany` демо-сущностей:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\OneToMany;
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

$unitField = DemoUnitTable::getEntity()->getField('GROUP');
$groupField = DemoUnitGroupTable::getEntity()->getField('UNITS');

echo 'GROUP ' . var_export($unitField->getJoinType(), true) . "\n";
echo 'UNITS ' . var_export($groupField->getJoinType(), true) . "\n";
```

Код выведет:

```text
GROUP 'LEFT'
UNITS NULL
```

## Смотрите также

- [Relation::configureJoinType](configure-join-type.md)
- [Join::getTypes](../../../query/join/get-types.md)
