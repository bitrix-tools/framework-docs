---
title: Преобразовать объекты в массив EntityCollectionInterface::map
description: Метод EntityCollectionInterface::map вызывает функцию для каждого объекта коллекции и возвращает массив результатов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollectionInterface::map` вызывает функцию для каждого объекта коллекции и возвращает массив результатов. Коллекция не меняется.

Сигнатура метода в интерфейсе `Bitrix\Main\Entity\EntityCollectionInterface`:

```php
public function map(callable $callback): array;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию преобразования. Функция получает объект и возвращает любое значение |

## Возвращаемое значение

Метод возвращает массив значений, которые вернула функция, — по одному на каждый объект.

Реализация [EntityCollection::map](../entity-collection/map.md) вызывает функцию `array_map`, поэтому порядок значений совпадает с порядком объектов, а ключи — номера от нуля.

## Примеры

**Пример.** Функция собирает идентификаторы объектов любой коллекции с интерфейсом:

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

function collectIds(EntityCollectionInterface $collection): array
{
    return $collection->map(function (EntityInterface $item)
    {
        return $item->getId();
    });
}

$units = new EntityCollection(new DemoUnit(5), new DemoUnit(7));

echo implode(', ', collectIds($units));
```

Код выведет `5, 7`.

## Смотрите также

- [EntityCollection::map](../entity-collection/map.md)
- [EntityCollectionInterface::filter](filter.md)
