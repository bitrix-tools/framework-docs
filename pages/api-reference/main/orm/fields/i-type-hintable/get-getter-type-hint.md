---
title: Получить тип значения геттера ITypeHintable::getGetterTypeHint
description: Метод ITypeHintable::getGetterTypeHint возвращает строку с типом значения, которое возвращает геттер поля ORM. Генератор аннотаций подставляет эту строку в аннотацию @method класса объекта сущности.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ITypeHintable::getGetterTypeHint` возвращает тип значения геттера поля у объекта ORM, например `getId` для поля `ID`. Метод возвращает тип строкой для PHPDoc, а генератор аннотаций подставляет эту строку в аннотацию `@method` класса объекта сущности.

Сигнатура метода в интерфейсе `Bitrix\Main\ORM\Fields\ITypeHintable`:

```php
public function getGetterTypeHint();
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

Nullable-режим хранится в самом поле. Его включает метод `configureNullable` или параметр `nullable` конструктора поля, а метод типа только читает этот признак.

Генератор аннотаций вызывает метод у каждого поля сущности и подставляет результат в аннотацию `@method` геттера. Для коллекции тот же тип записывается с суффиксом `[]`.

Реализация `Relations\Relation` объявляет в докблоке исключения `\Bitrix\Main\ArgumentException` и `\Bitrix\Main\SystemException`.

## Примеры

**Пример.** Код выводит тип геттера для поля `ID` и поля `LOGIN` таблицы `UserTable`:

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entity = UserTable::getEntity();

foreach (['ID', 'LOGIN'] as $name)
{
    $field = $entity->getField($name);
    echo $name . ': ' . $field->getGetterTypeHint() . "\n";
}
```

Код выведет:

```text
ID: \int
LOGIN: \string
```

## Смотрите также

- [ITypeHintable](index.md)
- [ITypeHintable::getSetterTypeHint](get-setter-type-hint.md)
- [ScalarField::getGetterTypeHint](../scalar-field/get-getter-type-hint.md)
