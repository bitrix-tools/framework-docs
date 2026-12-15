---
title: Отобрать объекты по условию EntityCollection::filter
description: Метод EntityCollection::filter возвращает новую коллекцию того же класса из объектов, для которых функция вернула true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollection::filter` возвращает новую коллекцию из объектов, для которых функция вернула `true`. Метод не меняет исходную коллекцию.

Сигнатура метода в классе `Bitrix\Main\Entity\EntityCollection`:

```php
public function filter(callable $callback): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию проверки. Функция получает только объект, без ключа, и возвращает значение, которое метод приводит к `true` или `false` |

## Возвращаемое значение

Метод возвращает коллекцию того же класса, что исходная. Объекты в ней идут в прежнем порядке, ключи — номера от нуля. Если ни один объект не подошел, метод возвращает пустую коллекцию.

## Особенности

Метод создает коллекцию конструктором класса `new static(...)` и передает отобранные объекты отдельными аргументами. Если наследник переопределяет конструктор, новый конструктор тоже должен принимать объекты отдельными аргументами.

## Примеры

**Пример.** Код отбирает объекты коллекции наследника и выводит класс результата и число объектов:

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

final class DemoUnitCollection extends EntityCollection
{
    protected static function getEntityClass(): string
    {
        return DemoUnit::class;
    }
}

$units = new DemoUnitCollection(new DemoUnit(1), new DemoUnit(2), new DemoUnit(3));

$heavy = $units->filter(function (DemoUnit $unit)
{
    return $unit->getId() > 1;
});

echo get_class($heavy) . ' ' . $heavy->count() . ' ' . $units->count();
```

Код выведет `DemoUnitCollection 2 3`.

## Смотрите также

- [EntityCollection::find](find.md)
- [EntityCollection::map](map.md)
