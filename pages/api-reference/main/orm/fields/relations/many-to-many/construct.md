---
title: Создать поле связи ManyToMany::__construct
description: Конструктор ManyToMany создает поле связи «многие ко многим» с именем и связанной сущностью.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ManyToMany::__construct` создает поле связи «многие ко многим». Поле создают в методе `getMap` сущности, которая описывает связь со своей стороны.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function __construct($name, $referenceEntity)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя поля связи, например `AUTHORS` |
| referenceEntity\* | `string`, `Bitrix\Main\ORM\Entity` | Задает связанную сущность — имя класса, например `DemoAuthorTable::class`, или объект `Entity`. Окончание `Table` и ведущая обратная косая черта в имени необязательны |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Параметр `name` пустой |

## Особенности

Конструктор не загружает связанную сущность. ORM загрузит ее при первом обращении к связи, например в запросе или в методе [getMediatorEntity](get-mediator-entity.md).

Имя класса конструктор нормализует методом `Entity::normalizeName` — добавляет обратную косую черту в начало и убирает окончание `Table`. Метод `getRefEntityName` возвращает имя в таком виде. Объект `Entity` конструктор сохраняет как есть и берет его полное имя.

Аргумента для условия связи и массива `$parameters`, как у класса [Reference](../reference/index.md), у конструктора нет. Таблицу связи и имена столбцов задают методы `configure*`.

## Примеры

**Пример.** Код создает два поля с разной записью имени класса и выводит нормализованное имя:

```php
<?php
use Bitrix\Main\ORM\Fields\Relations\ManyToMany;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tablePostfix = new ManyToMany('AUTHORS', 'DemoAuthorTable');
$witNamespace = new ManyToMany('AUTHORS', '\Demo\Author');

echo $tablePostfix->getRefEntityName() . PHP_EOL;
echo $witNamespace->getRefEntityName() . PHP_EOL;
```

Код выведет `\DemoAuthor` и `\Demo\Author`.

## Смотрите также

- [Reference::__construct](../reference/construct.md)
- [ManyToMany::getMediatorEntity](get-mediator-entity.md)
