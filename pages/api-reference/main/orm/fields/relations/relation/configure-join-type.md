---
title: Задать тип соединения таблиц Relation::configureJoinType
description: Метод Relation::configureJoinType приводит тип соединения к верхнему регистру, сверяет его со списком Join::getTypes и записывает в поле связи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Relation::configureJoinType` записывает в поле связи тип соединения таблиц и возвращает это же поле для цепочки вызовов. Регистр переданного типа не важен.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\Relation`:

```php
public function configureJoinType($type)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type\* | `string` | Задает тип соединения таблиц: `INNER`, `LEFT`, `LEFT OUTER`, `RIGHT` или `RIGHT OUTER`. Метод приводит значение к верхнему регистру |

Сигнатура PHP не объявляет тип `type`.

## Возвращаемое значение

Метод возвращает поле связи, у которого вызван, — объект `Relation`. Поэтому вызов ставят в цепочку за конструктором поля.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Тип не входит в список метода `Join::getTypes`. Текст исключения называет тип, имя поля и класс сущности |

## Особенности

Допустимые типы метод берет из метода [Join::getTypes](../../../query/join/get-types.md). Тот же список сверяет конструктор поля `Reference`, но неизвестный тип из параметра `join_type` он пропускает без ошибки.

Если поле создали через `new` и оно не входит в карту сущности, ссылка на сущность у него пустая. В этом случае вместо `ArgumentException` вызов прерывается ошибкой `Error` с текстом `Call to a member function getDataClass() on null`.

## Примеры

**Пример.** Код задает полю `GROUP` тип соединения в нижнем регистре и выводит записанное значение:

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
            (new Reference('GROUP', DemoUnitGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID')))
                ->configureJoinType('left outer'),
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('GROUP');

echo $field->getJoinType();
```

Код выведет `LEFT OUTER`.

## Смотрите также

- [Relation::getJoinType](get-join-type.md)
- [Join::getTypes](../../../query/join/get-types.md)
