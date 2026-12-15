---
title: Проверить, пуста ли коллекция EntityCollection::isEmpty
description: Метод EntityCollection::isEmpty возвращает true, если в коллекции нет объектов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollection::isEmpty` проверяет, есть ли в коллекции объекты.

Сигнатура метода в классе `Bitrix\Main\Entity\EntityCollection`:

```php
public function isEmpty(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если в коллекции нет объектов, и `false`, если есть хотя бы один.

## Примеры

**Пример.** Код отбирает объекты по условию и проверяет, нашлось ли что-нибудь:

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

$units = new EntityCollection(new DemoUnit(1), new DemoUnit(2));

$found = $units->filter(function (DemoUnit $unit)
{
    return $unit->getId() > 5;
});

var_dump($found->isEmpty());
```

Код выведет `bool(true)`.

## Смотрите также

- [EntityCollection::count](count.md)
- [EntityCollection::filter](filter.md)
