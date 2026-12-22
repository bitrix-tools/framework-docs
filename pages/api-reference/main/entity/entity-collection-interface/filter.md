---
title: Отобрать объекты по условию EntityCollectionInterface::filter
description: Метод EntityCollectionInterface::filter возвращает новую коллекцию того же класса из объектов, для которых функция вернула true. Исходная коллекция не меняется.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollectionInterface::filter` возвращает новую коллекцию из объектов, для которых функция проверки вернула `true`. Метод объявляет тип возврата `static` — новая коллекция того же класса, что и исходная.

Сигнатура метода в интерфейсе `Bitrix\Main\Entity\EntityCollectionInterface`:

```php
public function filter(callable $callback): static;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию проверки. Функция получает объект и возвращает значение, которое приводится к `true` или `false` |

## Возвращаемое значение

Метод возвращает новую коллекцию того же класса. Если ни один объект не подошел, коллекция пустая.

Реализация [EntityCollection::filter](../entity-collection/filter.md) отбирает объекты функцией `array_filter` и создает новую коллекцию конструктором того же класса. Исходная коллекция не меняется.

## Примеры

**Пример.** Функция отбирает из любой коллекции с интерфейсом объекты с идентификатором больше заданного. Код выводит класс результата и число объектов в исходной и новой коллекциях:

```php
<?php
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

final class DemoUnitCollection extends EntityCollection
{
    protected static function getEntityClass(): string
    {
        return DemoUnit::class;
    }
}

function idsAbove(EntityCollectionInterface $collection, int $minId): EntityCollectionInterface
{
    return $collection->filter(function (EntityInterface $item) use ($minId)
    {
        return $item->getId() > $minId;
    });
}

$units = new DemoUnitCollection(new DemoUnit(1), new DemoUnit(2), new DemoUnit(3));
$filtered = idsAbove($units, 1);

echo get_class($filtered) . ': ' . count($units) . ' -> ' . count($filtered);
```

Код выведет `DemoUnitCollection: 3 -> 2`.

## Смотрите также

- [EntityCollection::filter](../entity-collection/filter.md)
- [EntityCollectionInterface::find](find.md)
- [EntityCollectionInterface::map](map.md)
