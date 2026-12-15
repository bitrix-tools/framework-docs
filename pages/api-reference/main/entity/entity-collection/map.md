---
title: Преобразовать объекты в массив EntityCollection::map
description: Метод EntityCollection::map вызывает функцию для каждого объекта коллекции и возвращает массив результатов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollection::map` вызывает функцию для каждого объекта коллекции и возвращает массив результатов. Так из коллекции получают список значений, например идентификаторов или кодов.

Сигнатура метода в классе `Bitrix\Main\Entity\EntityCollection`:

```php
public function map(callable $callback): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию преобразования. Функция получает только объект, без ключа, и возвращает значение для массива |

## Возвращаемое значение

Метод возвращает массив с ключами от нуля в порядке объектов коллекции. Значения — результаты функции. Для пустой коллекции метод возвращает пустой массив.

## Примеры

**Пример.** Код получает массив идентификаторов объектов коллекции:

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

$units = new EntityCollection(new DemoUnit(5), new DemoUnit(7));

$ids = $units->map(function (DemoUnit $unit)
{
    return $unit->getId();
});

echo json_encode($ids);
```

Код выведет `[5,7]`.

## Смотрите также

- [EntityCollection::filter](filter.md)
- [EntityCollection::getIterator](get-iterator.md)
