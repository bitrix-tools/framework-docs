---
title: Найти объект по условию EntityCollectionInterface::find
description: Метод EntityCollectionInterface::find возвращает первый объект коллекции, для которого функция вернула true, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollectionInterface::find` возвращает объект коллекции, для которого функция проверки вернула `true`.

Сигнатура метода в интерфейсе `Bitrix\Main\Entity\EntityCollectionInterface`:

```php
public function find(callable $callback): ?EntityInterface;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию проверки. Функция получает объект и возвращает значение, которое приводится к `true` или `false` |

## Возвращаемое значение

Метод возвращает подходящий объект [EntityInterface](../entity-interface/index.md). Если подходящего объекта нет, метод возвращает `null`.

Реализация [EntityCollection::find](../entity-collection/find.md) проверяет объекты по порядку добавления и возвращает первый подходящий. Вторым аргументом функция получает ключ объекта — номер от нуля.

## Примеры

**Пример.** Функция ищет объект по идентификатору в любой коллекции с интерфейсом:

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

function findById(EntityCollectionInterface $collection, mixed $id): ?EntityInterface
{
    return $collection->find(function (EntityInterface $item) use ($id)
    {
        return $item->getId() === $id;
    });
}

$units = new EntityCollection(new DemoUnit(1, 'kg'), new DemoUnit(2, 'g'));

echo findById($units, 2)?->getCode() . "\n";
var_dump(findById($units, 3));
```

Код выведет:

```text
g
NULL
```

## Смотрите также

- [EntityCollection::find](../entity-collection/find.md)
- [EntityCollectionInterface::filter](filter.md)
