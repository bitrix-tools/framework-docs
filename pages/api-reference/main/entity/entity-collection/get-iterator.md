---
title: Получить итератор коллекции EntityCollection::getIterator
description: Метод EntityCollection::getIterator возвращает ArrayIterator по объектам коллекции. Через него коллекцию обходят в foreach.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollection::getIterator` возвращает итератор по объектам коллекции. Класс реализует интерфейс PHP `IteratorAggregate`, поэтому `foreach` получает итератор этим методом.

Сигнатура метода в классе `Bitrix\Main\Entity\EntityCollection`:

```php
public function getIterator(): \ArrayIterator
```

## Возвращаемое значение

Метод возвращает объект `\ArrayIterator`. Ключи — номера объектов от нуля в порядке добавления, значения — объекты коллекции.

## Особенности

Итератор получает копию списка объектов на момент вызова. Объекты, которые код добавил в коллекцию после вызова, в итератор не попадают.

## Примеры

**Пример.** Код обходит коллекцию в `foreach` и выводит ключи и идентификаторы:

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

$units = new EntityCollection(new DemoUnit(10), new DemoUnit(20));

foreach ($units as $key => $unit)
{
    echo $key . '=' . $unit->getId() . ' ';
}
```

Код выведет `0=10 1=20`.

**Пример.** Код получает итератор, затем добавляет объект в коллекцию и сравнивает число элементов:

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

$units = new EntityCollection(new DemoUnit(1));
$iterator = $units->getIterator();
$units->add(new DemoUnit(2));

echo $units->count() . ' ' . $iterator->count();
```

Код выведет `2 1`.

## Смотрите также

- [EntityCollection::map](map.md)
- [EntityCollection::count](count.md)
