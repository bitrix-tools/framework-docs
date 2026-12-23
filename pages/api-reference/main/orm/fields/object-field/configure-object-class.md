---
title: Добавить класс объекта ObjectField::configureObjectClass
description: Метод ObjectField::configureObjectClass добавляет класс объекта, который поле принимает, и возвращает поле для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ObjectField::configureObjectClass` добавляет класс объекта в список допустимых значений поля. Метод можно вызывать в цепочке настройки поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ObjectField`:

```php
public function configureObjectClass($objectClass)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| objectClass\* | `string`, `string[]` | Имя класса или массив имен классов, которые поле принимает |

Сигнатура PHP не объявляет тип `objectClass`.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжать цепочкой.

## Особенности

- Метод приводит имя класса к полному виду: если строка не начинается с `\`, метод подставляет его сам.
- Метод добавляет классы к уже заданным, а не заменяет список. Повторный вызов с тем же классом добавит его второй раз.
- Проверка значения по этому списку выполняется в методе [cast](cast.md).

## Примеры

**Пример.** Код добавляет два класса объектов и выводит список:

```php
<?php
use Bitrix\Main\ORM\Fields\ObjectField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field =
    (new ObjectField('DEMO_DATA'))
        ->configureObjectClass(DateTime::class)
        ->configureObjectClass('ArrayObject')
;

echo implode(', ', $field->getObjectClasses());
```

Код выведет `\DateTime, \ArrayObject`.

## Смотрите также

- [ObjectField::getObjectClasses](get-object-classes.md)
- [ObjectField::cast](cast.md)
