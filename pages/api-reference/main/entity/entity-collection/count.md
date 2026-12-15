---
title: Получить число объектов EntityCollection::count
description: Метод EntityCollection::count возвращает число объектов в коллекции. Тот же результат дает функция count().
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollection::count` возвращает число объектов в коллекции. Класс реализует интерфейс PHP `Countable`, поэтому функция `count($collection)` вызывает этот же метод.

Сигнатура метода в классе `Bitrix\Main\Entity\EntityCollection`:

```php
public function count(): int
```

## Возвращаемое значение

Метод возвращает число объектов, для пустой коллекции — `0`.

## Примеры

**Пример.** Код выводит число объектов методом и функцией `count`:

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

$units = new EntityCollection(new DemoUnit(1), new DemoUnit(2), new DemoUnit(3));

echo $units->count() . ' ' . count($units);
```

Код выведет `3 3`.

## Смотрите также

- [EntityCollection::isEmpty](is-empty.md)
