---
title: Добавить объект в коллекцию EntityCollection::add
description: Метод EntityCollection::add проверяет класс объекта и добавляет объект в конец коллекции.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollection::add` проверяет класс объекта и добавляет объект в конец коллекции. Защищенный статический метод `getEntityClass` задает класс элементов, в базовом классе это `EntityInterface`.

Сигнатура метода в классе `Bitrix\Main\Entity\EntityCollection`:

```php
public function add(EntityInterface $item): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| item\* | [EntityInterface](../entity-interface/index.md) | Задает объект, который нужно добавить |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Объект не относится к классу элементов коллекции, который задает метод `getEntityClass` |

## Особенности

Метод не проверяет повторы. Если добавить один объект дважды или два объекта с одинаковым [getId](../entity-interface/get-id.md), коллекция сохранит оба. Этим метод отличается от [Collection::add](../../orm/objectify/collection/add.md) коллекции ORM, которая не хранит два объекта с одним первичным ключом.

## Примеры

**Пример.** Код добавляет один объект дважды и выводит число элементов:

```php
<?php
use Bitrix\Main\Entity\EntityCollection;
use Bitrix\Main\Entity\EntityInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit implements EntityInterface
{
    public function __construct(private int $id)
    {
    }

    public function getId(): mixed
    {
        return $this->id;
    }
}

$unit = new DemoUnit(1);

$units = new EntityCollection();
$units->add($unit);
$units->add($unit);

echo $units->count();
```

Код выведет `2`.

## Смотрите также

- [EntityCollection::__construct](construct.md)
- [EntityCollection::find](find.md)
