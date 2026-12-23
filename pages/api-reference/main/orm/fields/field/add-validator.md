---
title: Добавить валидатор Field::addValidator
description: Метод Field::addValidator добавляет валидатор поля и возвращает объект поля. До первого Field::getValidators метод только откладывает валидатор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::addValidator` добавляет валидатор в список поля. Валидатор проверяет значение в методе [validateValue](validate-value.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function addValidator($validator)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| validator\* | [`Bitrix\Main\ORM\Fields\Validators\Validator`](../validators/validator/index.md), `callable` | Валидатор или функция проверки |

Сигнатура PHP не объявляет тип `validator`.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжать цепочкой.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Элемент не является объектом `Validators\Validator` и не вызывается как callable. Текст исключения — `Validators of "…" field of "…" entity should be a Validator\Base or callback` |

## Особенности

- До первого вызова [getValidators](get-validators.md) метод только откладывает валидатор в отдельный список. Проверка типа происходит позже, когда список собирается.
- После первого вызова метод добавляет валидатор сразу и проверяет тип в этот момент.
- Текст исключения содержит класс сущности: метод берет его через `$this->entity->getDataClass()`. У поля без сущности `entity` равно `null`, поэтому PHP вместо `SystemException` выбрасывает `Error` с текстом `Call to a member function getDataClass() on null`.
- Валидатор получает в методе проверки значение, первичный ключ, строку данных и само поле.

## Примеры

**Пример.** Код передает число вместо валидатора и выводит текст исключения:

```php
<?php
use Bitrix\Main\SystemException;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = UserTable::getEntity()->getField('LOGIN');

try
{
    $field->addValidator(42);
    $field->getValidators();
}
catch (SystemException $e)
{
    echo $e->getMessage();
}
```

Код выведет:

```text
Validators of "LOGIN" field of "\Bitrix\Main\UserTable" entity should be a Validator\Base or callback
```

## Смотрите также

- [Field::getValidators](get-validators.md)
- [Field::validateValue](validate-value.md)
