---
title: Проверить тип значения ObjectField::cast
description: Метод ObjectField::cast проверяет, что значение относится к заданным классам объектов, и возвращает значение без преобразования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ObjectField::cast` проверяет, что значение относится к одному из классов, которые задает [configureObjectClass](configure-object-class.md). Метод не преобразует значение, а только проверяет тип.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ObjectField`:

```php
public function cast($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Проверяемое значение |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает переданное значение без изменений.

## Особенности

- Если классы объектов не заданы, метод сразу возвращает значение и ничего не проверяет.
- Значение неподходящего типа метод не отвергает: он выводит предупреждение `E_USER_WARNING` с текстом `Invalid value type ... for ... field` и возвращает значение. Текст предупреждения содержит полное имя сущности и имя поля.
- Полное имя сущности метод берет у поля. У поля без сущности предупреждение не строится и PHP выбрасывает `Error` с текстом `Call to a member function getFullName() on null`.
- Значение `Bitrix\Main\DB\SqlExpression` метод не выделяет: выражение не относится к заданным классам и тоже дает предупреждение.

## Примеры

**Пример.** Код проверяет значение поля с заданным классом объекта и поле без классов:

```php
<?php
use Bitrix\Main\ORM\Fields\ObjectField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$typedField = (new ObjectField('DEMO_DATA'))->configureObjectClass(DateTime::class);
$date = new DateTime('2026-01-02');

var_dump($typedField->cast($date) === $date);

$plainField = new ObjectField('DEMO_DATA');

var_dump($plainField->cast('demo'));
```

Код выведет:

```text
bool(true)
string(4) "demo"
```

## Смотрите также

- [ObjectField::configureObjectClass](configure-object-class.md)
- [ObjectField::getObjectClasses](get-object-classes.md)
- [IReadable::cast](../i-readable/cast.md)
