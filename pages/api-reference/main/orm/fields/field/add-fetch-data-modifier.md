---
title: Добавить модификатор выборки Field::addFetchDataModifier
description: Метод Field::addFetchDataModifier добавляет функцию преобразования значения после выборки и возвращает объект поля. До первого Field::getFetchDataModifiers метод откладывает модификатор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::addFetchDataModifier` добавляет функцию, которая преобразует значение поля после выборки из базы данных.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function addFetchDataModifier($modifier)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| modifier\* | `callable` | Функция, которая получает значение, объект запроса `Query`, строку выборки и псевдоним колонки, а возвращает новое значение |

Сигнатура PHP не объявляет тип `modifier`.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжать цепочкой.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Модификатор не вызывается как callable. Текст исключения — `Modifier of "…" field of "…" entity should be a callback` |

## Особенности

- До первого вызова [getFetchDataModifiers](get-fetch-data-modifiers.md) метод только откладывает модификатор. Проверка типа происходит позже, когда список собирается.
- После первого вызова метод добавляет модификатор сразу и проверяет тип в этот момент.
- Текст исключения содержит класс сущности: метод берет его через `$this->entity->getDataClass()`. У поля без сущности `entity` равно `null`, поэтому PHP вместо `SystemException` выбрасывает `Error` с текстом `Call to a member function getDataClass() on null`.

## Примеры

**Пример.** Код передает строку вместо функции и выводит текст исключения:

```php
<?php
use Bitrix\Main\SystemException;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = UserTable::getEntity()->getField('LOGIN');

try
{
    $field->addFetchDataModifier('demo_not_callable');
    $field->getFetchDataModifiers();
}
catch (SystemException $e)
{
    echo $e->getMessage();
}
```

Код выведет:

```text
Modifier of "LOGIN" field of "\Bitrix\Main\UserTable" entity should be a callback
```

## Смотрите также

- [Field::getFetchDataModifiers](get-fetch-data-modifiers.md)
