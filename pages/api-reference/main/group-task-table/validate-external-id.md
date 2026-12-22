---
title: Получить валидаторы внешнего идентификатора привязки GroupTaskTable::validateExternalId
description: Метод GroupTaskTable::validateExternalId возвращает валидаторы поля EXTERNAL_ID — проверку, что значение не длиннее 50 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GroupTaskTable::validateExternalId` возвращает валидаторы поля `EXTERNAL_ID` — внешнего идентификатора привязки группы к уровню доступа. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\GroupTaskTable`:

```php
public static function validateExternalId()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Значение длиной до 50 символов проходит проверку. Валидатор не проверяет минимальную длину.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если значение длиннее 50 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Пустая строка проходит проверку, потому что у валидатора нет минимальной длины.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\GroupTaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (GroupTaskTable::validateExternalId() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 50`.

**Пример 2.** Код проверяет запись со значением поля `EXTERNAL_ID` длиной 51 символ:

```php
<?php
use Bitrix\Main\GroupTaskTable;
use Bitrix\Main\ORM\Data\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
GroupTaskTable::checkFields($result, null, [
    'GROUP_ID' => 2,
    'TASK_ID' => 1,
    'EXTERNAL_ID' => str_repeat('a', 51),
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `EXTERNAL_ID BX_INVALID_VALUE`.

## Смотрите также

- [GroupTaskTable](index.md)
- [LengthValidator](../orm/fields/validators/length-validator/index.md)
