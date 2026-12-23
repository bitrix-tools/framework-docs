---
title: Добавить модификатор сохранения Field::addSaveDataModifier
description: Метод Field::addSaveDataModifier добавляет функцию преобразования значения перед сохранением и возвращает объект поля. До первого Field::getSaveDataModifiers метод откладывает модификатор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::addSaveDataModifier` добавляет функцию, которая преобразует значение поля перед записью в базу данных.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function addSaveDataModifier($modifier)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| modifier\* | `callable` | Функция, которая получает значение и строку данных, а возвращает преобразованное значение |

Сигнатура PHP не объявляет тип `modifier`.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжать цепочкой.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Модификатор не вызывается как callable. Текст исключения — `Save modifier of "…" field of "…" entity should be a callback` |

## Особенности

- До первого вызова [getSaveDataModifiers](get-save-data-modifiers.md) метод только откладывает модификатор. Проверка типа происходит позже, когда список собирается.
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
    $field->addSaveDataModifier('demo_not_callable');
    $field->getSaveDataModifiers();
}
catch (SystemException $e)
{
    echo $e->getMessage();
}
```

Код выведет:

```text
Save modifier of "LOGIN" field of "\Bitrix\Main\UserTable" entity should be a callback
```

## Смотрите также

- [Field::getSaveDataModifiers](get-save-data-modifiers.md)
