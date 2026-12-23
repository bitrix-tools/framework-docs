---
title: Получить тип значения сеттера ITypeHintable::getSetterTypeHint
description: Метод ITypeHintable::getSetterTypeHint возвращает строку с типом значения, которое принимает сеттер поля ORM. Генератор аннотаций подставляет эту строку в аннотацию @method класса объекта сущности.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ITypeHintable::getSetterTypeHint` возвращает тип значения сеттера поля у объекта ORM, например `setLogin` для поля `LOGIN`. Метод возвращает тип строкой для PHPDoc, а генератор аннотаций подставляет эту строку в аннотацию `@method` класса объекта сущности.

Сигнатура метода в интерфейсе `Bitrix\Main\ORM\Fields\ITypeHintable`:

```php
public function getSetterTypeHint();
```

## Возвращаемое значение

Метод возвращает строку. Вид строки определяет реализация поля.

| Реализация | Возвращаемое значение |
| --- | --- |
| `ScalarField` | `\string` |
| `IntegerField` | `\int` |
| `FloatField` | `\float` |
| `BooleanField` | `\boolean` |
| `DateField` | `\Bitrix\Main\Type\Date` |
| `DatetimeField` | `\Bitrix\Main\Type\DateTime` |
| `ArrayField` | `array` |
| [`ObjectField`](../object-field/index.md) | Список классов объектов через вертикальную черту или `mixed`, если классы не заданы |
| [`Relations\Relation`](../relations/relation/index.md) | Имя класса объекта связанной сущности |

У `ScalarField` и его наследников, если колонка допускает `NULL`, к типу добавляется префикс `null|`. `ObjectField` дописывает `null` в конец списка классов, а `Relations\Relation` `NULL` не учитывает.

## Особенности

Помимо собственного типа значения, сеттер скалярного поля принимает объект `\Bitrix\Main\DB\SqlExpression`. Генератор аннотаций дописывает этот класс в аннотацию `@method` рядом с типом из метода.

Nullable-режим хранится в поле и влияет на оба метода одинаково. Реализация `Relations\Relation` объявляет в докблоке исключения `\Bitrix\Main\ArgumentException` и `\Bitrix\Main\SystemException`.

## Примеры

**Пример.** Код выводит тип сеттера для поля `ID` и поля `LOGIN` таблицы `UserTable`:

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entity = UserTable::getEntity();

foreach (['ID', 'LOGIN'] as $name)
{
    $field = $entity->getField($name);
    echo $name . ': ' . $field->getSetterTypeHint() . "\n";
}
```

Код выведет:

```text
ID: \int
LOGIN: \string
```

## Смотрите также

- [ITypeHintable](index.md)
- [ITypeHintable::getGetterTypeHint](get-getter-type-hint.md)
- [ScalarField::getSetterTypeHint](../scalar-field/get-setter-type-hint.md)
