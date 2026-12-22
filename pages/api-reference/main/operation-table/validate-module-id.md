---
title: Получить валидаторы идентификатора модуля OperationTable::validateModuleId
description: Метод OperationTable::validateModuleId возвращает валидаторы поля MODULE_ID — проверку, что значение не длиннее 50 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OperationTable::validateModuleId` возвращает валидаторы поля `MODULE_ID` — идентификатора модуля, который объявил операцию. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\OperationTable`:

```php
public static function validateModuleId()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Значение длиной до 50 символов проходит проверку. Валидатор не проверяет минимальную длину.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если значение длиннее 50 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Пустая строка проходит проверку валидатора, но не проходит проверку обязательного поля. Для пустого значения результат содержит ошибку с кодом `BX_EMPTY_REQUIRED`.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\OperationTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (OperationTable::validateModuleId() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 50`.

**Пример 2.** Код проверяет запись со значением поля `MODULE_ID` длиной 51 символ:

```php
<?php
use Bitrix\Main\OperationTable;
use Bitrix\Main\ORM\Data\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
OperationTable::checkFields($result, null, [
    'NAME' => 'demo_api_operation',
    'MODULE_ID' => str_repeat('a', 51),
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `MODULE_ID BX_INVALID_VALUE`.

## Смотрите также

- [OperationTable::validateName](validate-name.md)
- [OperationTable::validateDescription](validate-description.md)
- [OperationTable::validateBinding](validate-binding.md)
- [LengthValidator](../orm/fields/validators/length-validator/index.md)
