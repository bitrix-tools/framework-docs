---
title: Привести значение к типу поля IReadable::cast
description: Метод IReadable::cast приводит значение к типу поля. Приведение задает реализация, поэтому IntegerField возвращает число, а StringField обрезает строку до длины поля, если для поля задан размер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IReadable::cast` приводит значение к типу поля. Приведение задает реализация, поэтому одно и то же значение разные поля превращают по-разному. Поле `IntegerField` возвращает число, поле `StringField` обрезает строку до длины поля, если для поля задан размер, [DatetimeField](../datetime-field/index.md) превращает строку в объект даты.

Сигнатура метода в интерфейсе `Bitrix\Main\ORM\Fields\IReadable`:

```php
public function cast($value);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение, которое нужно привести к типу поля |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает значение типа поля. Докблок объявляет только `mixed`, поэтому конкретный тип определяет реализация. Метод `IntegerField::cast` возвращает `int`, метод `StringField::cast` — `string`, метод `DatetimeField::cast` — объект `Bitrix\Main\Type\DateTime`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ObjectException` | Строку нельзя разобрать как дату. Исключение бросают поля даты и времени при создании объекта `DateTime` |

## Особенности

Значение `SqlExpression` метод возвращает без изменений. Так поступают `IntegerField::cast` и `StringField::cast`, чтобы выражение попало в SQL как есть.

Если поле допускает `null` и значение равно `null`, методы `IntegerField::cast` и `StringField::cast` возвращают `null`. Сравнение с `null` идет до приведения типа.

Метод вызывается из `Query\Result::fetchRowInternal`, когда ORM читает запись, и из `EntityObject::__call`, когда значение приходит через сеттер объекта ORM, например `setName`.

## Примеры

**Пример.** Код приводит строку к типу поля `ID` таблицы пользователей:

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = UserTable::getEntity()->getField('ID');

var_dump($field->cast('15'));
```

Код выведет `int(15)`.

## Смотрите также

- [ExpressionField::cast](../expression-field/cast.md)
- [IReadable::convertValueFromDb](convert-value-from-db.md)
- [ScalarField](../scalar-field/index.md)
