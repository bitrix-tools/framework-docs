---
title: Создать коллекцию EntityCollection::__construct
description: Конструктор EntityCollection создает коллекцию и добавляет в нее переданные объекты с интерфейсом EntityInterface.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `EntityCollection::__construct` создает коллекцию и добавляет в нее переданные объекты. Конструктор передает каждый объект в метод [add](add.md) в порядке аргументов, поэтому проверяет класс так же, как при добавлении.

Сигнатура метода в классе `Bitrix\Main\Entity\EntityCollection`:

```php
public function __construct(EntityInterface ...$items)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| items | [EntityInterface](../entity-interface/index.md) | Задает объекты коллекции, каждый отдельным аргументом. Массив объектов передайте через оператор `...`. Без аргументов конструктор создает пустую коллекцию |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Объект не относится к классу элементов коллекции, который задает метод `getEntityClass` |

## Примеры

**Пример.** Код создает коллекцию из массива объектов и выводит число элементов:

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
}

final class DemoUnitCollection extends EntityCollection
{
    protected static function getEntityClass(): string
    {
        return DemoUnit::class;
    }
}

$list = [new DemoUnit(1, 'kg'), new DemoUnit(2, 'g')];
$units = new DemoUnitCollection(...$list);

echo $units->count();
```

Код выведет `2`.

**Пример.** Коллекция единиц измерения не принимает объект другого класса:

```php
<?php
use Bitrix\Main\ArgumentTypeException;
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

final class DemoStatus implements EntityInterface
{
    public function getId(): mixed
    {
        return 'new';
    }
}

final class DemoUnitCollection extends EntityCollection
{
    protected static function getEntityClass(): string
    {
        return DemoUnit::class;
    }
}

try
{
    $units = new DemoUnitCollection(new DemoUnit(1), new DemoStatus());
}
catch (ArgumentTypeException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `The value of an argument 'item' must be of type DemoUnit`.

## Смотрите также

- [EntityCollection::add](add.md)
- [EntityCollection::count](count.md)
