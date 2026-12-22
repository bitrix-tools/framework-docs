---
title: EntityCollection — коллекция объектов с идентификатором
description: Класс Bitrix\Main\Entity\EntityCollection хранит набор объектов с интерфейсом EntityInterface, проверяет их класс, ищет, фильтрует и обходит объекты. Модули наследуют его для своих коллекций.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Entity`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EntityCollection` хранит набор объектов, которые реализуют интерфейс [EntityInterface](../entity-interface/index.md). Коллекция проверяет класс каждого объекта при добавлении, ищет и фильтрует объекты по функции, преобразует их в массив. Коллекцию передают в `count()` и обходят в `foreach`.

Модули наследуют класс, чтобы задать класс элементов. Например, `Bitrix\Crm\V2\Public\Entity\Category\StageCollection` хранит только стадии направления CRM.

Класс лежит в файле `main/lib/Entity/EntityCollection.php` и не связан с ORM. Коллекция не читает и не сохраняет данные в базе данных. Имена вида `Bitrix\Main\Entity\DataManager` и `Bitrix\Main\Entity\Query` в том же пространстве имен — старые псевдонимы классов ORM из файла `main/include/compatibility.php`. Для объектов ORM есть своя коллекция — [Bitrix\Main\ORM\Objectify\Collection](../../orm/objectify/collection/index.md).

### Свой класс коллекции {#own-collection}

Защищенный статический метод `getEntityClass(): string` задает класс элементов. В `EntityCollection` он возвращает `EntityInterface::class`, поэтому базовая коллекция принимает любые объекты с интерфейсом. Наследник переопределяет метод и возвращает свой класс или интерфейс. Методы [__construct](construct.md) и [add](add.md) проверяют объект через `is_a` и выбрасывают `Bitrix\Main\ArgumentTypeException`, если класс не подходит.

Объекты лежат в защищенном свойстве `$items` — списке с ключами от нуля в порядке добавления. Наследник читает его в своих методах, например возвращает первый элемент.

Метод [filter](filter.md) создает новую коллекцию конструктором того же класса и передает ему отобранные объекты отдельными аргументами. Если наследник переопределяет конструктор, новый конструктор тоже должен принимать объекты отдельными аргументами.

**Пример.** Коллекция единиц измерения принимает только объекты `DemoUnit`:

```php
use Bitrix\Main\Entity\EntityCollection;

final class DemoUnitCollection extends EntityCollection
{
    public function first(): ?DemoUnit
    {
        return $this->items[0] ?? null;
    }

    protected static function getEntityClass(): string
    {
        return DemoUnit::class;
    }
}
```

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает коллекцию из переданных объектов | |
| [add](add.md) | Добавляет объект в конец коллекции | |
| [count](count.md) | Возвращает число объектов | |
| [isEmpty](is-empty.md) | Проверяет, пуста ли коллекция | |
| [getIterator](get-iterator.md) | Возвращает итератор для обхода объектов | |
| [find](find.md) | Возвращает первый объект, для которого функция вернула `true` | |
| [filter](filter.md) | Возвращает новую коллекцию из объектов, для которых функция вернула `true` | |
| [map](map.md) | Возвращает массив результатов функции для каждого объекта | |

## Интерфейсы

Класс реализует интерфейс [Bitrix\Main\Entity\EntityCollectionInterface](../entity-collection-interface/index.md). Интерфейс объявляет методы `add`, `isEmpty`, `find`, `filter` и `map` и расширяет встроенные интерфейсы PHP `Countable` и `IteratorAggregate`. Через них работают `count($collection)` и `foreach`.

## Примеры

**Пример.** Код создает коллекцию единиц измерения и выводит коды объектов с идентификатором больше одного:

```php
<?php
use Bitrix\Main\Entity\EntityCollection;
use Bitrix\Main\Entity\EntityInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit implements EntityInterface
{
    public function __construct(private int $id, private string $code)
    {
    }

    public function getId(): mixed
    {
        return $this->id;
    }

    public function getCode(): string
    {
        return $this->code;
    }
}

final class DemoUnitCollection extends EntityCollection
{
    protected static function getEntityClass(): string
    {
        return DemoUnit::class;
    }
}

$units = new DemoUnitCollection(new DemoUnit(1, 'kg'), new DemoUnit(2, 'g'), new DemoUnit(3, 't'));

$codes =
    $units
        ->filter(function (DemoUnit $unit)
        {
            return $unit->getId() > 1;
        })
        ->map(function (DemoUnit $unit)
        {
            return $unit->getCode();
        })
;

echo implode(', ', $codes);
```

Код выведет `g, t`.

## Смотрите также

- [EntityInterface](../entity-interface/index.md)
- [Collection — коллекция объектов ORM](../../orm/objectify/collection/index.md)
- [Type\Collection — операции над массивами](../../type/collection/index.md)
