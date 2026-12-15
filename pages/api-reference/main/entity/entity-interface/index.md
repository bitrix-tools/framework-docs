---
title: EntityInterface — объект с идентификатором
description: Интерфейс Bitrix\Main\Entity\EntityInterface описывает объект с идентификатором. Коллекция EntityCollection принимает только такие объекты.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Entity`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Классы объектов данных с идентификатором реализуют интерфейс `EntityInterface`. Объект отдает идентификатор методом [getId](get-id.md). Класс выбирает тип идентификатора — число, строку или `null`, если объект еще не сохранен.

Коллекция [EntityCollection](../entity-collection/index.md) принимает только объекты с этим интерфейсом. Чтобы хранить свои объекты в коллекции, реализуйте в их классе `EntityInterface`.

Интерфейс лежит в файле `main/lib/Entity/EntityInterface.php` и не связан с ORM. Имена вида `Bitrix\Main\Entity\DataManager` и `Bitrix\Main\Entity\Base` — старые псевдонимы классов ORM из файла `main/include/compatibility.php`. Объект ORM — это [EntityObject](../../orm/objectify/entity-object/index.md), и он не реализует `EntityInterface`.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает идентификатор объекта | |

## Реализации

Среди реализаций — классы публичного API модуля CRM.

| Класс | Описание |
| --- | --- |
| `Bitrix\Crm\V2\Public\Entity\Category\Category` | Направление CRM |
| `Bitrix\Crm\V2\Public\Entity\Category\Stage` | Стадия направления. Метод `getId` возвращает полный код стадии, например `C2:NEW` |

## Примеры

**Пример.** Класс единицы измерения реализует интерфейс. Код хранит объекты в коллекции и ищет объект по идентификатору:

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

$unit = $units->find(function (DemoUnit $unit)
{
    return $unit->getId() === 2;
});

echo $unit->getCode();
```

Код выведет `g`.

## Смотрите также

- [EntityCollection](../entity-collection/index.md)
- [Collection — коллекция объектов ORM](../../orm/objectify/collection/index.md)
