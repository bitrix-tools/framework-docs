---
title: EntityCollectionInterface — коллекция объектов с идентификатором
description: 'Интерфейс Bitrix\Main\Entity\EntityCollectionInterface описывает коллекцию объектов EntityInterface — добавление, поиск, фильтрацию, преобразование, подсчет и обход в foreach.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Entity`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `EntityCollectionInterface` описывает коллекцию объектов, которые реализуют [EntityInterface](../entity-interface/index.md). Указывайте интерфейс в типе параметра или результата, если коду неважно, какой класс коллекции он получит. Готовая реализация — класс [EntityCollection](../entity-collection/index.md). Свою коллекцию обычно наследуют от него, а не пишут с нуля.

Интерфейс расширяет встроенные интерфейсы PHP `Countable` и `IteratorAggregate`. Поэтому реализация объявляет еще методы `count(): int` и `getIterator(): \Traversable`. Коллекцию можно передать в функцию `count()` и обойти в цикле `foreach`.

Интерфейс лежит в файле `main/lib/Entity/EntityCollectionInterface.php` и не связан с ORM. Для объектов ORM есть своя коллекция — [Bitrix\Main\ORM\Objectify\Collection](../../orm/objectify/collection/index.md).

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [add](add.md) | Добавляет объект в коллекцию | |
| [isEmpty](is-empty.md) | Проверяет, пуста ли коллекция | |
| [find](find.md) | Возвращает первый объект, для которого функция вернула `true` | |
| [filter](filter.md) | Возвращает новую коллекцию из объектов, для которых функция вернула `true` | |
| [map](map.md) | Возвращает массив результатов функции для каждого объекта | |

## Реализации

| Класс | Описание |
| --- | --- |
| [EntityCollection](../entity-collection/index.md) | Хранит объекты в порядке добавления и проверяет их класс. Наследник задает класс объектов в методе `getEntityClass` |

## Примеры

**Пример.** Функция принимает любую коллекцию с интерфейсом и выводит число объектов и их коды. Код передает в функцию коллекцию `EntityCollection`:

```php
<?php
use Bitrix\Main\Entity\EntityCollection;
use Bitrix\Main\Entity\EntityCollectionInterface;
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

function printUnits(EntityCollectionInterface $units): void
{
    echo count($units) . ':';

    foreach ($units as $unit)
    {
        echo ' ' . $unit->getCode();
    }
}

printUnits(new EntityCollection(new DemoUnit(1, 'kg'), new DemoUnit(2, 'g')));
```

Код выведет `2: kg g`.

## Смотрите также

- [EntityCollection](../entity-collection/index.md)
- [EntityInterface](../entity-interface/index.md)
- [Collection — коллекция объектов ORM](../../orm/objectify/collection/index.md)
