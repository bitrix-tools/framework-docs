---
title: Добавить объект в коллекцию EntityCollectionInterface::add
description: Метод EntityCollectionInterface::add добавляет объект EntityInterface в коллекцию. Реализация проверяет класс объекта и выбрасывает исключение, если класс не подходит.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollectionInterface::add` добавляет объект в коллекцию. По описанию интерфейса метод проверяет класс объекта и выбрасывает исключение, если коллекция не принимает такие объекты.

Сигнатура метода в интерфейсе `Bitrix\Main\Entity\EntityCollectionInterface`:

```php
public function add(EntityInterface $item): void;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| item\* | [EntityInterface](../entity-interface/index.md) | Задает объект, который нужно добавить |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Коллекция не принимает объекты такого класса. Реализация [EntityCollection::add](../entity-collection/add.md) выбрасывает наследника этого класса — `Bitrix\Main\ArgumentTypeException` |

## Примеры

**Пример.** Коллекция `DemoUnitCollection` принимает только объекты `DemoUnit`. Функция добавляет объект в любую коллекцию с интерфейсом и сообщает об отказе. Код добавляет единицу измерения и объект другого класса:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Entity\EntityCollection;
use Bitrix\Main\Entity\EntityCollectionInterface;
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

final class DemoCurrency implements EntityInterface
{
    public function getId(): mixed
    {
        return 'EUR';
    }
}

final class DemoUnitCollection extends EntityCollection
{
    protected static function getEntityClass(): string
    {
        return DemoUnit::class;
    }
}

function addItem(EntityCollectionInterface $collection, EntityInterface $item): void
{
    try
    {
        $collection->add($item);
    }
    catch (ArgumentException $exception)
    {
        echo 'Rejected ' . $item->getId() . "\n";
    }
}

$units = new DemoUnitCollection();

addItem($units, new DemoUnit(1));
addItem($units, new DemoCurrency());

echo 'Count: ' . count($units);
```

Код выведет:

```text
Rejected EUR
Count: 1
```

## Смотрите также

- [EntityCollection::add](../entity-collection/add.md)
- [EntityCollectionInterface::isEmpty](is-empty.md)
