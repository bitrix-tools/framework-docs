---
title: Получить идентификатор объекта EntityInterface::getId
description: Метод EntityInterface::getId возвращает идентификатор объекта. Класс, который реализует интерфейс, сам выбирает тип идентификатора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityInterface::getId` возвращает идентификатор объекта. Класс, который реализует интерфейс, сам решает, откуда взять значение и какого оно типа.

Сигнатура метода в интерфейсе `Bitrix\Main\Entity\EntityInterface`:

```php
public function getId(): mixed;
```

## Возвращаемое значение

Метод возвращает идентификатор объекта. Интерфейс объявляет тип `mixed`, реализация может сузить его. Например, стадия CRM — класс `Bitrix\Crm\V2\Public\Entity\Category\Stage` — возвращает строку с кодом стадии или `null`, если код не задан.

## Особенности

Коллекция [EntityCollection](../entity-collection/index.md) не вызывает метод `getId`. Коллекция не ищет объекты по идентификатору и не проверяет повторы. Чтобы найти объект по идентификатору, передайте условие в [EntityCollection::find](../entity-collection/find.md).

## Примеры

**Пример.** Класс единицы измерения возвращает числовой идентификатор:

```php
<?php
use Bitrix\Main\Entity\EntityInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit implements EntityInterface
{
    public function __construct(private int $id)
    {
    }

    public function getId(): int
    {
        return $this->id;
    }
}

$unit = new DemoUnit(3);

var_dump($unit->getId());
```

Код выведет `int(3)`.

## Смотрите также

- [EntityCollection::find](../entity-collection/find.md)
- [EntityCollection](../entity-collection/index.md)
