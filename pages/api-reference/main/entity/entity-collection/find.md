---
title: Найти объект по условию EntityCollection::find
description: Метод EntityCollection::find возвращает первый объект коллекции, для которого функция вернула true, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityCollection::find` возвращает первый объект коллекции, для которого функция вернула `true`. Метод проверяет объекты по порядку добавления и останавливается на первом подходящем.

Сигнатура метода в классе `Bitrix\Main\Entity\EntityCollection`:

```php
public function find(callable $callback): ?EntityInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию проверки. Функция получает объект и его ключ — номер от нуля — и возвращает значение, которое метод приводит к `true` или `false` |

## Возвращаемое значение

Метод возвращает первый подходящий объект [EntityInterface](../entity-interface/index.md). Если подходящего объекта нет, метод возвращает `null`.

## Примеры

**Пример.** Код ищет единицу измерения по идентификатору:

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

$units = new EntityCollection(new DemoUnit(1, 'kg'), new DemoUnit(2, 'g'));

$unit = $units->find(function (DemoUnit $unit, int $key)
{
    return $unit->getId() === 2;
});

echo $unit?->getCode() ?? 'not found';
```

Код выведет `g`.

## Смотрите также

- [EntityCollection::filter](filter.md)
- [EntityInterface::getId](../entity-interface/get-id.md)
