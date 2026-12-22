---
title: Проверить, пуста ли коллекция EntityCollectionInterface::isEmpty
description: Метод EntityCollectionInterface::isEmpty возвращает true, если в коллекции нет ни одного объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollectionInterface::isEmpty` проверяет, есть ли в коллекции объекты.

Сигнатура метода в интерфейсе `Bitrix\Main\Entity\EntityCollectionInterface`:

```php
public function isEmpty(): bool;
```

## Возвращаемое значение

Метод возвращает `true`, если в коллекции нет объектов, иначе `false`. Реализация [EntityCollection::isEmpty](../entity-collection/is-empty.md) возвращает тот же результат, что проверка `count($collection) === 0`.

## Примеры

**Пример.** Функция выводит сообщение, если коллекция пуста, иначе — число объектов. Код вызывает функцию для пустой коллекции и для коллекции из одного объекта:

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

function describe(EntityCollectionInterface $units): string
{
    return $units->isEmpty() ? 'No units' : 'Units: ' . count($units);
}

echo describe(new EntityCollection()) . "\n";
echo describe(new EntityCollection(new DemoUnit(1)));
```

Код выведет:

```text
No units
Units: 1
```

## Смотрите также

- [EntityCollection::isEmpty](../entity-collection/is-empty.md)
- [EntityCollectionInterface::add](add.md)
